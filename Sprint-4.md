# Sprint 4

## Repository & Project Management

**Flutter Repository:** https://github.com/Moviles202620/Flutter-G25

**Kotlin Repository:** https://github.com/Moviles202620/Kotlin-G25

**Kanban Board:** https://github.com/orgs/Moviles202620/projects/7

# Value Proposition

Goatly is a mobile-first platform built in Flutter (Staff App) and Kotlin (Student App) that centralizes occasional job opportunities at Universidad de los Andes, replacing the current system of mass emails and dispersed channels. The value proposition rests on four pillars solidified across all sprints:

**Implemented features:** Secure login with biometric authentication, job offer creation and management, applicant list views with academic filters (GPA, semester, career), analytics dashboards answering multiple business questions, full-text application search with offline history, student rating system, user profile with theme preferences, payment document upload for job compensation, application history tracking, and a complete offline-first architecture backed by a multi-tier caching stack.

**Answered business questions:** Staff can make data-driven decisions — which offers attract the most applicants, what is the average GPA per offer, how long before a posting receives its first application, what is the application acceptance rate, and which applicants are the most academically qualified. Students can track their own application history, earnings by category, and academic competitiveness per offer.

**Proposed revenue model:** Institutional subscription for academic units (departments and deanships) that publish offers frequently; a per-successful-hire commission reported through the platform; and licensing of the analytics module to other Colombian universities that face the same occasional-hiring inefficiency.

**Collected data:** Application timestamps, acceptance/rejection rates, GPA distributions by academic program, average application counts per student per semester, student earnings by job category, and payment document metadata. These data points allow the university to optimize its occasional hiring process and generate reports for its administrative bodies.

---

# Implemented Business Questions

> The Sprint 4 BQs below are **different** from those in Sprint 2 and Sprint 3. Each team member implements one new BQ for this sprint.

| # | Business Question | Type | Rationale | Implemented By | Platform | Sprint |
|---|---|---|---|---|---|---|
| **BQ15** | What is the average number of days a job offer remains open before being closed or filled? | Type 2 | This offer-lifecycle metric allows the institution to understand the average urgency of its occasional positions, optimize publication durations, and plan hiring capacity. Computed from the `created_at` and `closed_at` timestamps on the `offers` table in the FastAPI/PostgreSQL backend. | Santiago Reyes | Flutter | **Sprint 4** |
| **BQ16** | What is the distribution of application statuses (pending, accepted, rejected) across all offers this semester? | Type 3 | A feature-analysis question that lets staff evaluate the overall health of the hiring pipeline. Detects bottlenecks (e.g., many applications stuck as "pending" for weeks) and guides product decisions about the review flow. Served by a new `/analytics/status-distribution` endpoint on the FastAPI backend. | David Hernandez | Flutter | **Sprint 4** |
| **BQ17** | Which staff members have the highest offer-creation rate in the last 30 days? | Type 3 | Measures platform adoption by the staff side. A low rate indicates friction in the offer-creation flow. Allows the product team to prioritize improvements. Served by a new `/analytics/staff-activity` endpoint on the FastAPI backend. | Guillermo Hernández | Flutter | **Sprint 4** |
| **BQ18** | What are my earnings broken down by category, and how am I progressing towards my savings goal? | Type 2 | Allows students to analyze their earnings by job category and track savings goals for financial planning. Data aggregated from applications table grouped by offer category and stored in DataStore. | Nicolás Torres | Kotlin | **Sprint 4** |
| **BQ19** | What is the history of my application statuses over time? | Type 2 | Allows students to track the chronological progression of their job applications, identifying patterns in acceptance and rejection over time. Computed from GET /applications/my (existing endpoint) sorted by created_at descending. Displayed in ApplicationHistoryScreen as a bar chart grouped by date showing inscriptions, accepted, and rejected per day, plus a summary card with total, accepted, pending, and rejected counts. | Isabella Lozano | Kotlin | **Sprint 4** |
| **BQ20** | [Question] | [Type] | [Rationale] | Andrés Cárdenas | Kotlin | **Sprint 4** |

---

# Micro-Optimization Strategies

## Flutter — Staff App

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities |
|---|---|---|
| **1. Analytics Dashboards — Parallel Load** | **Objective:** Measure CPU usage and total load time when opening the analytics hub screen that triggers multiple HTTP calls to the FastAPI backend, comparing sequential vs. parallel execution. | 1. Log in to the staff app. 2. Navigate to the Analytics Hub screen. 3. Record total time to render all cards using Flutter DevTools > Performance. 4. Exit and re-enter to measure LRU cache hit. 5. Force-pull to refresh and measure cold fetch again. |
| **2. Offer List Scrolling — Image Memory Optimization** | **Objective:** Reduce memory usage and eliminate frame drops during fast scrolling of the offer list, by constraining `CachedNetworkImage` decode dimensions to the actual display size. | 1. Navigate to the Offer List screen. 2. Scroll rapidly down and up through 20+ offer cards that contain network images. 3. Open Flutter DevTools > Memory and record heap usage. 4. Open Flutter DevTools > Performance and record FPS (frames per second). |
| **3. Application Search — Debounce Optimization** | **Objective:** Significantly reduce CPU saturation and UI thread rebuilds during text input in the application search bar, by decoupling every keystroke from the expensive filter+rebuild operation. | 1. Navigate to the Application Search screen. 2. Rapidly type "ingenieria" without pausing. 3. Capture the CPU flame chart in Flutter DevTools > CPU Profiler before and after applying debounce. 4. Compare frame rendering in the Timeline Events view. |

---

### Performance Evaluation

#### 1. Analytics Dashboards — Parallel Load

**Problem identified:** The analytics hub screen previously loaded BQ2, BQ3, and BQ7 data through three sequential `await` calls. Total wait time was the sum `t_BQ2 + t_BQ3 + t_BQ7 ≈ 2.1 s`. In the profiler, this appeared as three consecutive blocks of CPU activity with cascading `FutureBuilder` rebuilds — each card triggered an independent `setState` as its data arrived.

**Problematic code (before):**

```dart
// analytics_viewmodel.dart — BEFORE
Future<void> loadAllAnalytics() async {
  final bq2 = await _apiService.fetchGpaPerOffer();      // ~800 ms
  final bq3 = await _apiService.fetchAcceptanceRate();   // ~600 ms
  final bq7 = await _apiService.fetchTimeToFirstApp();   // ~700 ms

  _bq2Data = bq2;
  _bq3Data = bq3;
  _bq7Data = bq7;
  notifyListeners();
}
```

**Profiler observation (before):** The CPU flame chart shows three sequential blue blocks separated by idle periods while awaiting each response. The `FutureBuilder` for each dashboard card rebuilds independently, producing three distinct `Element.rebuild` cycles.

<img width="1472" height="694" alt="image" src="https://github.com/user-attachments/assets/6c679329-43fc-4a8d-b192-0ff9c99a7cb7" />

**Optimization implemented — `Future.wait` + LRU cache check:**

```dart
// analytics_viewmodel.dart — AFTER
Future<void> loadAllAnalytics() async {
  final cachedBq2 = _lruCache.get('bq2');
  final cachedBq3 = _lruCache.get('bq3');
  final cachedBq7 = _lruCache.get('bq7');

  if (cachedBq2 != null && cachedBq3 != null && cachedBq7 != null) {
    _bq2Data = cachedBq2;
    _bq3Data = cachedBq3;
    _bq7Data = cachedBq7;
    notifyListeners();
    return;
  }

  final results = await Future.wait([
    _apiService.fetchGpaPerOffer(),
    _apiService.fetchAcceptanceRate(),
    _apiService.fetchTimeToFirstApp(),
  ]);

  _bq2Data = results[0];
  _bq3Data = results[1];
  _bq7Data = results[2];

  _lruCache.put('bq2', results[0]);
  _lruCache.put('bq3', results[1]);
  _lruCache.put('bq7', results[2]);

  notifyListeners();
}
```

**Result:** Load time reduced from ~2.1 s to ~max(800, 600, 700) ms ≈ 800 ms. A single `notifyListeners()` at the end replaces three cascading rebuilds, eliminating the redundant `Element.rebuild` cycles visible in the flame chart.

<img width="1472" height="642" alt="image" src="https://github.com/user-attachments/assets/2c2bb46a-fd9a-46ef-b7cd-67c8fdf31a6b" />

---

#### 2. Offer List Scrolling — Image Memory Optimization

**Problem identified:** Profile images on offer cards were decoded at their original server resolution (up to 1920×1080 px) but displayed in a thumbnail of roughly 80×80 px. This caused excessive heap usage (~200 MB for a 20-card list) and jank frames during fast scroll, visible as red bars in the Flutter frame timeline.

**Problematic code (before):**

```dart
// offer_card.dart — BEFORE
CachedNetworkImage(
  imageUrl: offer.imageUrl ?? '',
  fit: BoxFit.cover,
  placeholder: (context, url) => const CircularProgressIndicator(),
  errorWidget: (context, url, error) => const Icon(Icons.business_center),
)
```

**Profiler observation (before):** Memory heap shows spikes on scroll as Flutter decodes full-resolution images. Frame timeline shows repeated red bars (>16 ms) on fast scroll.

<img width="1472" height="656" alt="image" src="https://github.com/user-attachments/assets/466fae75-fce7-49ce-9d68-fb78d528b33f" />

**Optimization implemented:**

```dart
// offer_card.dart — AFTER
RepaintBoundary(
  child: CachedNetworkImage(
    imageUrl: offer.imageUrl ?? '',
    fit: BoxFit.cover,
    memCacheWidth: 160,
    memCacheHeight: 160,
    maxWidthDiskCache: 160,
    maxHeightDiskCache: 160,
    placeholder: (context, url) => Container(
      color: Colors.grey[200],
      child: const Center(child: CircularProgressIndicator(strokeWidth: 2)),
    ),
    errorWidget: (context, url, error) => Container(
      color: Colors.grey[200],
      child: const Icon(Icons.business_center, color: Colors.grey),
    ),
  ),
)
```

```dart
// offers_screen.dart — AFTER
ListView.builder(
  itemCount: offers.length,
  addAutomaticKeepAlives: false,
  addRepaintBoundaries: true,
  cacheExtent: 400.0,
  itemBuilder: (context, index) {
    return OfferCard(
      key: ValueKey(offers[index].id),
      offer: offers[index],
    );
  },
)
```

**Result:** Memory usage reduced from ~200 MB to ~40 MB for a 20-card list. Frame timeline shows consistent 60 fps on fast scroll (no red bars).

<img width="1472" height="646" alt="image" src="https://github.com/user-attachments/assets/6b8c8a84-1377-4e9a-a4dc-27e63ba9042a" />

<img width="1472" height="620" alt="image" src="https://github.com/user-attachments/assets/4bd4f48f-c137-414d-a0f4-db5ec67bc1d8" />

---

#### 3. Application Search — Debounce Optimization

**Problem identified:** The application search `TextField` fired `_viewModel.filterApplications(value)` on every single keystroke via `onChanged`. Typing "ingenieria" (9 characters) triggered 9 full widget-tree rebuilds of the application list, saturating the CPU main thread with redundant `drawFrame` → `BuildOwner.buildScope` → `Element.rebuild` cycles.

**Problematic code (before):**

```dart
// applications_search_screen.dart — BEFORE
TextField(
  onChanged: (value) {
    _viewModel.filterApplications(value);
  },
  decoration: const InputDecoration(
    hintText: 'Search applications...',
    prefixIcon: Icon(Icons.search),
  ),
)
```

**Profiler observation (before):** The CPU flame chart shows a solid "wall of blue" — an unbroken block of CPU activity spanning the entire typing session (~1.2 s). Multiple repeated "mountain" shapes appear at intervals, each representing a complete `_drawFrame` cycle. The Timeline Events view shows red jank bars for frames exceeding 16 ms.

<img width="1472" height="626" alt="image" src="https://github.com/user-attachments/assets/0e6b5aec-a4ca-47a7-9631-a482fa9a2335" />

<img width="1472" height="538" alt="image" src="https://github.com/user-attachments/assets/1c9904c3-0139-405f-9a54-766197077fbe" />

**Optimization implemented — 500 ms debounce `Timer`:**

```dart
// applications_search_screen.dart — AFTER
import 'dart:async';

class _ApplicationsSearchScreenState extends State<ApplicationsSearchScreen> {
  Timer? _debounce;

  @override
  void dispose() {
    _debounce?.cancel();
    super.dispose();
  }

  void _onSearchChanged(String value) {
    if (_debounce?.isActive ?? false) _debounce!.cancel();
    _debounce = Timer(const Duration(milliseconds: 500), () {
      _viewModel.filterApplications(value);
    });
  }

  @override
  Widget build(BuildContext context) {
    return TextField(
      onChanged: _onSearchChanged,
      decoration: const InputDecoration(
        hintText: 'Search applications...',
        prefixIcon: Icon(Icons.search),
      ),
    );
  }
}
```

**Result:** Typing "ingenieria" in under 500 ms now produces only 1 rebuild instead of 9. The CPU flame chart shows large idle gaps during the typing phase and a single processing event at the end. Red jank bars disappear from the Timeline Events view, confirming stable 60 fps.

<img width="1472" height="626" alt="image" src="https://github.com/user-attachments/assets/7c4b4519-074b-4ad3-b025-5bcb9be09d36" />

<img width="1472" height="550" alt="image" src="https://github.com/user-attachments/assets/660204cc-c41d-4b8b-9306-58148e5c5083" />

---

## Kotlin — Student App

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities |
|---|---|---|
| **1. Redundant ApplicationCard Recomposition in MyApplicationsScreen** | **Objective:** Eliminate unnecessary Compose recomposition cycles triggered by filter state changes, reducing CPU usage by stabilizing item identity through explicit key mapping. | 1. Open MyApplicationsScreen in Android Studio Profiler (CPU tab). 2. Start CPU recording and navigate to "My Applications" section. 3. Rapidly toggle filter buttons ("All", "Accepted", "Rejected", "Pending") for 8-10 seconds to force repeated list filtering. 4. Stop recording and observe CPU flame chart showing high spike activity. 5. Apply key optimization fix. 6. Repeat steps 1-4 with same filter toggles and compare CPU reduction. |
| **2. Redundant applyFilters() Recomputation in HomeViewModel** | **Objective:** Eliminate unnecessary filter recomputations triggered when the same filter value is set multiple times (e.g., tapping the same category chip twice), reducing CPU usage by introducing reactive flow composition with `distinctUntilChanged()`. | 1. Open StudentHomeScreen in Android Studio Profiler (CPU — Find CPU Hotspots). 2. Start recording and navigate to the Home screen with offers loaded. 3. Rapidly tap the same category chip 5-6 times, then toggle "Solo próximas" on and off 4-5 times. 4. Stop recording and capture the CPU flame chart. 5. Apply `combine()` + `distinctUntilChanged()` optimization. 6. Repeat steps 1-4 with identical interactions and compare flame charts. |
| **3. Redundant recomposition of apps/stats derivations in MyApplicationsScreen — Andrés Cárdenas** | **Objective:** Eliminate redundant recomputations of `apps` and `stats` derived values on every recomposition of `MyApplicationsScreen`, by wrapping them in `derivedStateOf` so they only recompute when their upstream state (`uiState`, `searchQuery`, `filteredApplications`) actually changes. | 1. Open `MyApplicationsScreen` in Android Studio CPU Profiler. 2. Start CPU recording (Callstack Sample). 3. Navigate to "Mis aplicaciones" and rapidly toggle filter chips and type in the search bar for 10 seconds. 4. Stop recording and capture the CPU flame chart. 5. Apply `derivedStateOf` optimization. 6. Repeat identical interactions and compare flame chart. |

---

### Performance Evaluation

#### 1. Redundant ApplicationCard Recomposition in MyApplicationsScreen — Nicolás Torres

**Problem identified:** The `MyApplicationsScreen.kt` LazyColumn renders a list of applications without stable item keys. When filter state changes, Compose's diffing algorithm cannot identify which items remain stable across recompositions. This causes the entire list to be destroyed and reconstructed, even when individual `ApplicationCard` items logically represent the same data. Specifically, the `items(apps)` lambda lacks a `key` parameter, forcing Compose to recompose every card by position rather than by identity.

**Problematic code (before):**

```kotlin
// app/src/main/java/com/example/goatly/ui/applications/MyApplicationsScreen.kt — BEFORE
items(apps) { app ->
    ApplicationCard(app = app, onClick = { onNavigateToDetail(app) })
}
```

**Profiler observation (before):**

> CPU Profiler (Timeline tab) shows repeated high-amplitude spikes reaching ~21% CPU usage. When toggling filter buttons rapidly, the flame chart displays a dense wall of orange and red blocks in the Compose Layout and Draw threads, indicating continuous recomposition cycles. Frame timeline exhibits jank bars (red frames exceeding 16ms threshold) occurring at approximately 100-150ms intervals during active filtering.

**Optimization implemented:**

```kotlin
// app/src/main/java/com/example/goatly/ui/applications/MyApplicationsScreen.kt — AFTER
items(apps, key = { app -> app.id }) { app ->
    ApplicationCard(app = app, onClick = { onNavigateToDetail(app) })
}
```

**Result:**

<img width="1710" height="745" alt="image" src="https://github.com/user-attachments/assets/9320b4d1-e7fd-437f-9cb4-7688a0ef69ef" />

> CPU usage reduced from ~21% to ~10% during rapid filter toggling (52% reduction). Frame timeline jank bars decreased significantly; sustained 60 FPS achieved during filter transitions. Compose Layout thread flamechart shows 60-70% fewer recomposition calls. Stable item keying allows Compose to recognize that ApplicationCard instances with matching `app.id` values should preserve internal state and skip unnecessary rebuilds.

---

#### 2. Redundant applyFilters() Recomputation in HomeViewModel — Isabella Lozano

**Problem identified:** `HomeViewModel.applyFilters()` was called manually every time `selectCategory()` or `applyDistanceFilter()` was invoked, regardless of whether the filter values had actually changed. Tapping the same category chip twice, or toggling "Solo próximas" rapidly, triggered a full list recomputation on each call — iterating over all offers, applying date/category/distance filters, and sorting — even when the output would be identical to the previous result.

**Problematic code (before):**

```kotlin
// app/src/main/java/com/example/goatly/ui/home/HomeViewModel.kt — BEFORE
fun selectCategory(cat: String?) {
    _selectedCategory.value = cat
    applyFilters() // called unconditionally — runs even if cat == _selectedCategory.value
}

fun applyDistanceFilter(filter: DistanceFilter) {
    _distanceFilter.value = filter
    applyFilters() // called unconditionally — runs even if filter is identical
}

private fun applyFilters() {
    val cat = _selectedCategory.value
    val filter = _distanceFilter.value
    val now = Date()
    var result = _allOffers.value
    // full recomputation on every call regardless of input changes
    result = result.filter { it.dateTime.after(now) }
    if (cat != null) result = result.filter { it.category == cat }
    if (!filter.showRemote) result = result.filter { it.isOnSite }
    // ... sorting
    _offers.value = result
}
```

**Profiler observation (before):** The CPU flame chart (Find CPU Hotspots — Callstack Sample) shows repeated processing spikes in the main thread each time a filter is toggled. Multiple consecutive orange blocks appear in the `com.example.goatly` thread, representing redundant `applyFilters()` invocations triggered by identical input values.

> 📸 **Profiler — CPU Flame Chart BEFORE:**
>
> ![profiler_before](https://github.com/user-attachments/assets/8b3ae94a-3a87-41ce-9b22-4f024843e86d)

**Optimization implemented:**

```kotlin
// app/src/main/java/com/example/goatly/ui/home/HomeViewModel.kt — AFTER
// Isabella — Sprint 4: Micro-optimization — combine + distinctUntilChanged
// Before: applyFilters() was called manually on every filter change, recomputing
// the full list even when inputs had not changed (e.g. tapping the same category twice).
// After: combine() + distinctUntilChanged() ensures applyFilters() only triggers
// when _allOffers, _selectedCategory, _distanceFilter, or _showOnlyUpcoming
// actually change value — eliminating redundant recomputations.
init {
    viewModelScope.launch {
        combine(
            _allOffers,
            _selectedCategory,
            _distanceFilter,
            _showOnlyUpcoming
        ) { allOffers, category, filter, onlyUpcoming ->
            Triple(allOffers, category, Pair(filter, onlyUpcoming))
        }
            .distinctUntilChanged()
            .collect { (allOffers, category, filterPair) ->
                val (filter, onlyUpcoming) = filterPair
                applyFilters(allOffers, category, filter, onlyUpcoming)
            }
    }
    refresh()
}

fun selectCategory(cat: String?) {
    // Isabella — Sprint 4: Micro-optimization — no manual applyFilters() call needed
    // distinctUntilChanged() in combine() handles recomputation automatically
    _selectedCategory.value = cat
}

fun applyDistanceFilter(filter: DistanceFilter) {
    _distanceFilter.value = filter
}

private fun applyFilters(
    allOffers: List<OfferUiItem>,
    cat: String?,
    filter: DistanceFilter,
    onlyUpcoming: Boolean
) {
    // pure function — only runs when combine() detects actual value changes
    val now = Date()
    var result = allOffers
    if (onlyUpcoming) result = result.filter { it.dateTime.after(now) }
    if (cat != null) result = result.filter { it.category == cat }
    if (!filter.showRemote) result = result.filter { it.isOnSite }
    // ... sorting
    _offers.value = result
}
```

**Result:** The CPU flame chart after optimization shows significantly fewer processing events during the same interaction sequence. Tapping the same category chip multiple times no longer triggers recomputation — `distinctUntilChanged()` suppresses the downstream `collect` when the combined flow value is identical to the previous emission. CPU spikes are reduced in frequency and the flame chart shows larger idle gaps between active processing blocks.

> 📸 **Profiler — CPU Flame Chart AFTER:**
>
> ![profiler_after](https://github.com/user-attachments/assets/bd847a68-a44e-4850-9db1-e76e7d2ce14c)

---

#### 3. Redundant recomposition of apps/stats derivations in MyApplicationsScreen — Andrés Cárdenas

**Problem identified:** Inside the `Success`/`SuccessOffline` branch of `MyApplicationsScreen`, the `apps` and `stats` values were computed as plain `val` declarations on every recomposition of the screen. Since `MyApplicationsScreen` recomposes whenever any observed `StateFlow` changes (search query, filter, offline flag, rating stats), these derivations ran unconditionally — even when `uiState`, `searchQuery`, and `filteredApplications` had not changed. This caused unnecessary CPU work on every frame that triggered a recomposition for any reason.

**Problematic code (before):**

```kotlin
// app/src/main/java/com/example/goatly/ui/applications/MyApplicationsScreen.kt — BEFORE
val apps = if (searchQuery.isEmpty()) {
    when (val s = uiState) {
        is ApplicationsViewModel.UiState.Success -> s.response.applications
        is ApplicationsViewModel.UiState.SuccessOffline -> s.applications
        else -> emptyList()
    }
} else filteredApplications

val stats = when (val s = uiState) {
    is ApplicationsViewModel.UiState.Success -> s.response.stats
    is ApplicationsViewModel.UiState.SuccessOffline -> s.stats
    else -> null
}
```

**Profiler observation (before):**

<img width="1592" height="511" alt="image" src="https://github.com/user-attachments/assets/06e67a1a-24ca-4171-b1e2-e9d962a736c7" />

>
> CPU Profiler (Callstack Sample) shows that toggling filter chips or typing in the search bar produces repeated recomposition blocks for the entire `MyApplicationsScreen` composable tree. The `apps` and `stats` derivations appear in every recomposition cycle even when `uiState` has not changed — observable as redundant `MyApplicationsScreen` entries in the flame chart at high frequency.

**Optimization implemented — `derivedStateOf`:**

```kotlin
// app/src/main/java/com/example/goatly/ui/applications/MyApplicationsScreen.kt — AFTER
// Andrés — Sprint 4: Micro-optimization — derivedStateOf
val apps by remember {
    derivedStateOf {
        if (searchQuery.isEmpty()) {
            when (val s = uiState) {
                is ApplicationsViewModel.UiState.Success -> s.response.applications
                is ApplicationsViewModel.UiState.SuccessOffline -> s.applications
                else -> emptyList()
            }
        } else filteredApplications
    }
}

val stats by remember {
    derivedStateOf {
        when (val s = uiState) {
            is ApplicationsViewModel.UiState.Success -> s.response.stats
            is ApplicationsViewModel.UiState.SuccessOffline -> s.stats
            else -> null
        }
    }
}

val currentStats = stats  // local val for Kotlin smart cast compatibility
```

**Result:**

<img width="1710" height="745" alt="image" src="https://github.com/user-attachments/assets/f00f5e2a-19aa-4d39-a37d-3f5627615c3a" />

> After applying `derivedStateOf`, the CPU flame chart shows that `apps` and `stats` derivations no longer appear in every recomposition cycle. The flame chart shows fewer and shorter recomposition blocks for `MyApplicationsScreen`, with the derivation work consolidated only to frames where `uiState`, `searchQuery`, or `filteredApplications` actually changed.

---

# Functionalities

## Flutter — Staff App

The table below lists **all** features delivered across sprints, indicating which technical strategies are applied to each.

| Feature | Eventual Connectivity | Local Storage | Multi-threading | Caching | Sprint |
|---|---|---|---|---|---|
| a. Staff Login (Email + Password) | ✅ | ✅ (flutter_secure_storage) | ❌ | ✅ (JWT token) | Sprint 2 |
| b. Biometric Authentication | ✅ | ✅ (refresh token persisted) | ❌ | ✅ (session restore) | Sprint 2 |
| c. Job Offer Listing | ✅ | ✅ (shared_preferences JSON) | ❌ | ✅ (cache-first) | Sprint 2 |
| d. Job Offer Creation | ✅ (pending queue) | ✅ (pending_operations queue) | ❌ | ❌ | Sprint 2 |
| e. Offer Edit & Delete | ✅ (pending queue) | ✅ (pending_operations queue) | ❌ | ❌ | Sprint 2 |
| f. Applicant List View per Offer | ✅ | ✅ (keyed per-offer cache) | ❌ | ✅ | Sprint 2 |
| g. Applicant Filtering (GPA, Semester, Career) | ✅ | ✅ | ❌ | ✅ | Sprint 2 |
| h. BQ2 — GPA Analytics Dashboard | ✅ | ✅ (shared_preferences) | ❌ | ✅ (LRU + Hive) | Sprint 2 |
| i. BQ3 — Acceptance Rate Dashboard | ✅ | ✅ (shared_preferences) | ❌ | ✅ (LRU + Hive) | Sprint 2 |
| j. BQ6 — Applicant Profiles per Offer | ✅ | ✅ | ❌ | ✅ | Sprint 2 |
| k. Application Search (full-text) | ✅ | ✅ (sqflite — search history) | ❌ | ✅ (sqflite offline) | Sprint 2 |
| l. Offer Deadline Tracker | ✅ | ✅ | ❌ | ✅ | Sprint 2 |
| m. Top Applicants Leaderboard | ✅ | ✅ (shared_preferences) | ❌ | ✅ (LRU) | Sprint 2 |
| n. Push Alert Notifications | ✅ | ❌ | ❌ | ❌ | Sprint 2 |
| o. User Profile & Theme Adaptation | ✅ | ✅ | ❌ | ✅ | Sprint 2 |
| p. [S3] Offline Offer Browsing with Local Cache | ✅ | ✅ (shared_preferences) | ❌ | ✅ | Sprint 3 |
| q. [S3] BQ7 — Time-to-First-Application Dashboard | ✅ | ✅ (shared_preferences + Hive) | ✅ (Future.wait parallel) | ✅ (LRU + Hive) | Sprint 3 |
| r. [S3] BQ9 — High-GPA % per Offer | ✅ | ✅ (shared_preferences + Hive) | ✅ (Future.wait parallel) | ✅ (LRU + Hive) | Sprint 3 |
| s. [S3] BQ10 — Applications per Student per Semester | ✅ | ✅ (shared_preferences + Hive) | ✅ (Future.wait parallel) | ✅ (LRU + Hive) | Sprint 3 |
| t. [S3] LRU In-Memory Cache for Analytics | ✅ | ✅ | ✅ | ✅ | Sprint 3 |
| u. [S3] Search History with SQLite | ✅ | ✅ (sqflite) | ❌ | ✅ | Sprint 3 |
| **v. [S4] BQ16 — Application Status Distribution Dashboard** | ✅ | ✅ (shared_preferences) | ✅ (Future.wait) | ✅ (LRU + Hive) | **Sprint 4** |
| **w. [S4] BQ15 — Offer Lifecycle Analytics Screen** | ✅ | ✅ (shared_preferences) | ✅ (compute isolate + Future.wait) | ✅ (LRU + Hive) | **Sprint 4** |
| **x. [S4] BQ17 — Staff Activity Leaderboard** | ✅ | ✅ (shared_preferences) | ✅ (Future.wait) | ✅ (LRU + Hive) | **Sprint 4** |

---

### New Sprint 4 Views — Flutter

The Flutter team has 3 members, so 3 new views must be implemented (different from all Sprint 2 views).

| View | Implemented By | Sprint |
|---|---|---|
| `ApplicationStatusDistributionScreen` | David Hernandez | Sprint 4 |
| `OfferLifecycleScreen` | Santiago Reyes | Sprint 4 |
| `StaffActivityLeaderboardScreen` | Guillermo Hernández | Sprint 4 |

---

### Technical Implementation Details — Flutter

#### Eventual Connectivity Strategy

The Flutter Staff App uses an **offline-aware, cache-first architecture** consistent with Sprint 3, extended to all Sprint 4 features.

**General architecture:**
- A `ConnectivityService` built on `connectivity_plus` monitors network state via a Dart `Stream`.
- Write operations (create offer, change application status) are serialized into a `pending_operations` JSON queue stored in `shared_preferences` when offline.
- On connectivity restoration, the `SyncService` processes the queue in FIFO order via sequential `await` calls.
- Read operations use **cache-first**: serve local data immediately, then silently refresh in the background when online.

**Sprint 4 features — connectivity strategy:**

| Feature | Offline Scenario | Strategy |
|---|---|---|
| BQ16 — Status Distribution | Staff opens dashboard without connectivity | Cache-first: serves last payload from `shared_preferences` with a "Last updated: [timestamp]" label |
| BQ15 — Offer Lifecycle | Staff opens lifecycle screen offline | Cache-first: LRU (RAM) → Hive (disk) → shared_preferences → empty state with retry button |
| BQ17 — Staff Leaderboard | Staff opens ranking offline | Cache-first: same 3-tier fallback as BQ11 |

**Quality Scenario — BQ13 offline:**

| Attribute | Detail |
|---|---|
| Scenario Name | Staff opens the BQ16 application status distribution dashboard without internet |
| Quality Attributes | Eventual connectivity, offline usability |
| App Status & Context | Staff previously visited the dashboard with connectivity. The app is reopened offline. |
| Change in Context | Network is unavailable when the screen is navigated to. |
| Systemic Reaction | `AnalyticsViewModel` detects offline via `ConnectivityService`. Reads the BQ13 payload from `shared_preferences` (cached during the last online session). Renders the data with a yellow banner: "No connection — showing saved data." When connectivity is restored, a background refresh updates the data and the timestamp label silently. |

---

#### Local Storage Strategy — Flutter

The Flutter Staff App uses a **5-tier local storage architecture** established in Sprint 3 and extended in Sprint 4.

| Tier | Technology | Purpose | Latency |
|---|---|---|---|
| 1 | LRU Cache (`LinkedHashMap`, cap=10) | In-memory analytics cache for the active session | ~μs |
| 2 | Hive (`analytics_box`) | Fast persistent binary cache for analytics payloads | ~ms |
| 3 | `shared_preferences` (JSON) | Offer lists, applicant caches, analytics timestamps, pending queue | ~ms |
| 4 | `sqflite` (SQLite) | Search history with offline query serving; auto-pruned after 7 days | ~ms |
| 5 | `flutter_secure_storage` | JWT access + refresh tokens (Android Keystore encrypted) | ~ms |

**New keys added in Sprint 4 (`shared_preferences`):**

| Key | Content | Feature |
|---|---|---|
| `cached_bq15_offer_lifecycle` | JSON payload — average, min, max days offers remain open | BQ11 |
| `cached_bq16_status_distribution` | JSON payload — counts/percentages per application status | BQ13 |
| `cached_bq17_staff_leaderboard` | JSON payload — staff ranked by offer creation in last 30 days | BQ15 |
| `cached_bq15_timestamp` | ISO 8601 string — when BQ15 was last fetched | BQ15 |
| `cached_bq16_timestamp` | ISO 8601 string — when BQ16 was last fetched | BQ16 |
| `cached_bq17_timestamp` | ISO 8601 string — when BQ17 was last fetched | BQ17 |

**CRUD operations — BQ13 example:**

```dart
// analytics_cache_service.dart
Future<void> cacheBq16Data(Map<String, dynamic> data) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('cached_bq16_status_distribution', jsonEncode(data));
  await prefs.setString('cached_bq16_timestamp', DateTime.now().toIso8601String());
}

Future<Map<String, dynamic>?> getCachedBq16Data() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('cached_bq16_status_distribution');
  if (raw == null) return null;
  return jsonDecode(raw) as Map<String, dynamic>;
}
```

---

#### Multi-Threading Strategy — Flutter

Flutter uses Dart's single-threaded event loop with `async`/`await` for concurrency. Sprint 4 introduces two new patterns on top of those established in Sprint 3.

**Pattern 1 — `Future.wait`: Parallel fetch of Sprint 4 analytics (BQ11 + BQ13 + BQ15)**

```dart
// staff_analytics_viewmodel.dart
Future<void> loadSprint4Analytics() async {
  setLoading(true);

  if (_allInLru(['bq15', 'bq16', 'bq17'])) {
    setLoading(false);
    return;
  }

  final results = await Future.wait([
    _apiService.fetchOfferLifecycleData(),  // BQ15
    _apiService.fetchStatusDistribution(),  // BQ16
    _apiService.fetchStaffActivityLeaderboard(),  // BQ17
  ]);

  _bq15Data = results[0];
  _bq16Data = results[1];
  _bq17Data = results[2];

  await Future.wait([
    _cacheService.cacheBq15Data(results[0]),
    _cacheService.cacheBq16Data(results[1]),
    _cacheService.cacheBq17Data(results[2]),
  ]);

  setLoading(false);
  notifyListeners();
}
```

**Pattern 2 — `compute` (Dart Isolate): CPU-intensive lifecycle calculation (BQ11)**

```dart
// offer_lifecycle_service.dart
Future<OfferLifecycleStats> computeLifecycleStats(
    List<Map<String, dynamic>> rawOffers) async {
  return await compute(_calculateStats, rawOffers);
}

OfferLifecycleStats _calculateStats(List<Map<String, dynamic>> rawOffers) {
  final durations = rawOffers
      .where((o) => o['closed_at'] != null)
      .map((o) {
        final created = DateTime.parse(o['created_at'] as String);
        final closed  = DateTime.parse(o['closed_at']  as String);
        return closed.difference(created).inDays;
      })
      .toList();

  if (durations.isEmpty) return OfferLifecycleStats.empty();

  final avg = durations.reduce((a, b) => a + b) / durations.length;
  final max = durations.reduce((a, b) => a > b ? a : b);
  final min = durations.reduce((a, b) => a < b ? a : b);

  return OfferLifecycleStats(
    averageDays: avg,
    maxDays: max.toDouble(),
    minDays: min.toDouble(),
    totalOffers: durations.length,
  );
}
```

**Pattern 3 — `Timer` debounce: Application search input (micro-optimization)**

Already documented above in the Micro-Optimization section. The 500 ms debounce reduces the number of `filterApplications()` calls from N (one per keystroke) to 1 per typing burst.

**Threading model summary — Flutter Sprint 4:**

| Pattern | Feature | Purpose | Implemented By |
|---|---|---|---|
| `Future.wait` (3-way parallel) | Analytics Hub (BQ15 + BQ16 + BQ17) | Concurrent fetch — time = max instead of sum | All three members |
| `compute` (Dart Isolate) | BQ15 — lifecycle statistics | CPU-intensive computation off the UI thread | Santiago Reyes |
| `Future.wait` (3-way parallel) | Cache write after fetch | Write 3 caches simultaneously | All three members |
| `Timer` debounce (500 ms) | Application Search | Reduce rebuilds during text input | Guillermo Hernández |
| Fire-and-forget background | Offer list & analytics refresh | Silent background update without blocking UI | Santiago Reyes |
| `async`/`await` + `ConnectivityService` Stream | Pending-queue sync | Real-time network detection + FIFO queue flush | David Hernandez |

---

#### Caching Strategy — Flutter

Sprint 4 applies the same 4-tier cache stack established in Sprint 3 to all three new BQs.

**4-tier cache stack (Flutter Staff App):**

| Layer | Technology | Latency | Persistence | Applied To |
|---|---|---|---|---|
| 1 | LRU in-memory (`LinkedHashMap`, cap=10) | ~μs | Session only | All analytics endpoints |
| 2 | Hive (`analytics_box`) | ~ms | Across restarts | All analytics payloads |
| 3 | `shared_preferences` (JSON) | ~ms | Across restarts | Offer lists, applicant lists, analytics |
| 4 | FastAPI backend (PostgreSQL/Supabase) | ~s | Source of truth | Everything |

**Cache-first read pattern applied to BQ11, BQ13, BQ15:**

```dart
Future<Map<String, dynamic>> getStatusDistribution() async {
  final lruHit = _lruCache.get('bq16');
  if (lruHit != null) return lruHit;

  final hiveHit = _hiveBox.get('bq16');
  if (hiveHit != null) {
    _lruCache.put('bq16', hiveHit);
    _refreshInBackground('bq16');
    return hiveHit;
  }

  final prefsHit = await _cacheService.getCachedBq16Data();
  if (prefsHit != null) {
    _lruCache.put('bq16', prefsHit);
    _hiveBox.put('bq16', prefsHit);
    _refreshInBackground('bq16');
    return prefsHit;
  }

  final fresh = await _apiService.fetchStatusDistribution()  // BQ16;
  _lruCache.put('bq16', fresh);
  _hiveBox.put('bq16', fresh);
  await _cacheService.cacheBq16Data(fresh);
  return fresh;
}
```

**LRU Cache implementation (reused from Sprint 3):**

```dart
// lru_cache.dart
class LruCache<K, V> {
  final int capacity;
  final _map = LinkedHashMap<K, V>();

  V? get(K key) {
    if (!_map.containsKey(key)) return null;
    final value = _map.remove(key) as V;
    _map[key] = value;
    return value;
  }

  void put(K key, V value) {
    if (_map.containsKey(key)) _map.remove(key);
    if (_map.length >= capacity) _map.remove(_map.keys.first);
    _map[key] = value;
  }
}
```

---

## Kotlin — Student App

The table below lists **all** features delivered across sprints, indicating which technical strategies are applied to each.

| Feature | Eventual Connectivity | Local Storage | Multi-threading | Caching | Sprint |
|---|---|---|---|---|---|
| a. Student Login (Email + Password) | ✅ | ✅ (SharedPreferences JWT) | ❌ | ✅ | Sprint 2 |
| b. Student Registration with Career Dropdown | ✅ | ✅ (SharedPreferences) | ❌ | ❌ | Sprint 2 |
| c. Job Offer Listing with Dynamic Filters | ✅ | ✅ (in-memory OfferCache) | ❌ | ✅ (5-min TTL) | Sprint 2 |
| d. Offer Detail with Map & GPS Tracking | ✅ | ✅ | ❌ | ✅ | Sprint 2 |
| e. Apply to Offer with Form Dialog | ✅ | ✅ | ✅ (async/await calendar sync) | ❌ | Sprint 2 |
| f. Biometric Authentication | ✅ | ✅ (JWT in SharedPreferences) | ❌ | ✅ | Sprint 2 |
| g. [S3] My Applications — Offline History | ✅ | ✅ (Room + DataStore) | ✅ (async/await parallel) | ✅ (in-memory LRU) | Sprint 3 |
| h. [S3] Student Profile & Edit Profile | ✅ | ✅ (DataStore) | ✅ (withContext Dispatchers.IO) | ✅ | Sprint 3 |
| i. [S3] Password Strength Indicator | ❌ | ❌ | ❌ | ❌ | Sprint 3 |
| j. [S3] Calendar Sync with Queue | ✅ | ✅ (SharedPreferences queue) | ✅ (async/await parallel) | ❌ | Sprint 3 |
| k. [S3] In-Memory Offer Cache | ❌ | ✅ (OfferCache Singleton) | ❌ | ✅ (5-min TTL) | Sprint 3 |
| l. [S3] BQ12 — Average GPA per Offer | ✅ | ✅ (Room) | ✅ (async/await) | ✅ | Sprint 3 |
| m. [S3] BQ13 — Performance Breakdown (Rating) | ✅ | ✅ (Room computed) | ❌ | ✅ | Sprint 3 |
| n. [S3] Room Database for Offer Cache | ❌ | ✅ (Room GoatlyDatabase) | ❌ | ✅ | Sprint 3 |
| o. [S3] Offline Session Restore | ✅ | ✅ (SharedPreferences) | ❌ | ✅ | Sprint 3 |
| p. [S3] Biometric Double Authentication | ✅ | ✅ (SharedPreferences + JWT) | ✅ (Dispatchers.IO) | ✅ | Sprint 3 |
| q. [S3] BQ14 — Applications per Semester | ✅ | ✅ (Room) | ✅ (async/await triple parallel) | ✅ | Sprint 3 |
| **r. [S4] Occasional Job Analytics Dashboard (BQ18)** | ✅ | ✅ (Room + DataStore) | ✅ (async/await + Dispatchers.IO) | ✅ (5-min TTL + Room) | **Sprint 4** |
| **s. [S4] Job Calendar with Timeline & Conflict Detection** | ✅ | ✅ (Room) | ✅ (async/await + Dispatchers.IO) | ✅ (5-min TTL + Room) | **Sprint 4** |
| **t. [S4] Payment Documents Upload** | ✅ | ✅ (Room — PaymentInfoEntity: daviplata, phone, rut_url, cedula_url, pending flags) | ✅ (2 async(Dispatchers.IO) in parallel: Coroutine 1 uploads RUT + cedula to Supabase Storage; Coroutine 2 persists text to Room) | ✅ (PaymentInfoCache singleton, TTL 10 min) | **Sprint 4** |
| **u. [S4] Application History — BQ19** | ✅ | ✅ (Room via ApplicationsViewModel fallback) | ✅ (Dispatchers.IO via ApplicationsViewModel) | ✅ (ApplicationsViewModel in-memory cache) | **Sprint 4** |
| **[S4] [Andrés feature]** | | | | | **Sprint 4** |

---

### New Sprint 4 Views — Kotlin

| View | Implemented By | Sprint |
|---|---|---|
| `OccasionalJobAnalyticsScreen` | Nicolás Torres | Sprint 4 |
| `JobCalendarScreen` | Nicolás Torres | Sprint 4 |
| `PaymentDocumentsScreen` | Isabella Lozano | Sprint 4 |
| `ApplicationHistoryScreen` | Isabella Lozano | Sprint 4 |
| `[S4] [View name]` | Andrés Cárdenas | Sprint 4 |

---

### Technical Implementation Details — Kotlin

#### Eventual Connectivity Strategy

The Kotlin Student App implements an **offline-aware, cache-first architecture** with Room database persistence and fallback to local data. When the network is unavailable, a `WifiOff` icon banner displays at the top of affected screens with the message "Sin conexión — datos guardados".

**Sprint 4 features — connectivity strategy:**

| Feature | Offline Scenario | Strategy |
|---|---|---|
| BQ18 — Occasional Job Analytics (earnings, goals) | Student opens analytics dashboard offline | Cache-first: serve last Room payload with offline banner + timestamps |
| Job Calendar (timeline view) | Student opens calendar without connectivity | Cache-first: serve locally stored events from Room with conflict detection intact |
| Payment Documents Upload | Student opens PaymentDocumentsScreen offline | Text fields (Daviplata, phone) always saved to Room. Files marked as pendingUploadRut/pendingUploadCedula = true. Yellow WifiOff banner displayed. |
| Application History | Student opens ApplicationHistoryScreen offline | Cache-first: ApplicationsViewModel serves data from in-memory cache or Room (ApplicationDao). WifiOff banner displayed. |

**Quality Scenario — PaymentDocumentsScreen offline:**

| Attribute | Detail |
|---|---|
| Scenario Name | Student opens PaymentDocumentsScreen and saves documents without internet connectivity |
| Quality Attributes | Eventual connectivity, offline usability, data persistence |
| App Status & Context | Student navigates to PaymentDocumentsScreen without network connectivity. |
| Change in Context | Network is unavailable when the student taps "Guardar documentos". |
| Systemic Reaction | `PaymentDocumentsViewModel.savePaymentDocuments()` catches `IOException` on the file upload coroutine. Text fields (Daviplata, phone) are persisted to Room via `PaymentInfoEntity` regardless of connectivity. `pendingUploadRut` and/or `pendingUploadCedula` are set to `true` in Room. A yellow WifiOff banner is shown: "Sin conexión — el texto se guardó. Los archivos se subirán cuando haya red." Logcat tag: `GOATLY_EVC`. |

---

#### Local Storage Strategy — Kotlin

The Kotlin Student App uses a **2-tier local storage architecture** combining structured database and user preferences.

| Tier | Technology | Purpose | Latency |
|---|---|---|---|
| 1 | Room (SQLite) — `GoatlyDatabase` | Offers, applications, and payment document metadata with query support | ~ms |
| 2 | DataStore (Proto) | User preferences (language, dark mode, savings goals) encrypted and atomic | ~ms |

**New tables / fields added in Sprint 4:**

| Table / Key | Content | Feature |
|---|---|---|
| `payment_info` (Room table) | userId, daviplata, phone, rutUrl, cedulaUrl, pendingUploadRut, pendingUploadCedula, updatedAt | PaymentDocumentsScreen — Isabella Lozano |
| `analytics_cache` (Room table) | Cached earnings data with timestamp (5-min TTL validation) | BQ18 — Analytics Dashboard — Nicolás Torres |
| `calendar_events` (Room table) | Job events with start/end times for timeline display and conflict detection | Job Calendar — Nicolás Torres |
| `user_goals` (DataStore) | Savings goal target amount and currency, persisted across sessions | BQ18 — Savings Goal Tracker — Nicolás Torres |

**CRUD operations — PaymentInfoEntity example (Isabella Lozano):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/PaymentInfoDao.kt
// Isabella — Sprint 4: Local Storage — PaymentInfoDao

@Insert(onConflict = OnConflictStrategy.REPLACE)
suspend fun insertOrReplace(paymentInfo: PaymentInfoEntity)

@Query("SELECT * FROM payment_info WHERE userId = :userId")
suspend fun getByUserId(userId: Int): PaymentInfoEntity?

@Query("UPDATE payment_info SET rutUrl = :url, pendingUploadRut = 0, updatedAt = :updatedAt WHERE userId = :userId")
suspend fun updateRutUrl(userId: Int, url: String, updatedAt: Long = System.currentTimeMillis())

@Query("UPDATE payment_info SET pendingUploadRut = 1 WHERE userId = :userId")
suspend fun markRutPending(userId: Int)
```

**CRUD operations — BQ18 Analytics Cache example (Nicolás Torres):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/AnalyticsCache.kt
class AnalyticsCache {
    companion object {
        private const val CACHE_VALIDITY_MINUTES = 5
    }

    fun isCacheValid(lastFetch: Long): Boolean {
        val age = System.currentTimeMillis() - lastFetch
        return age < (CACHE_VALIDITY_MINUTES * 60 * 1000)
    }
}
```

---

#### Multi-Threading Strategy — Kotlin

Kotlin uses **coroutines** (Kotlin's native async model on Android) for lightweight concurrency. Sprint 4 introduces parallel loading patterns leveraging `async`/`await` with explicit `Dispatchers.IO` for network and database operations.

**Pattern 1 — Dual `async(Dispatchers.IO)` for parallel analytics fetch (Nicolás Torres):**

```kotlin
// app/src/main/java/com/example/goatly/ui/analytics/AnalyticsViewModel.kt
suspend fun loadAnalyticsData() = coroutineScope {
    val deferredApplications = async(Dispatchers.IO) {
        try { apiService.fetchApplications() }
        catch (e: Exception) { analyticsDao.getApplications() }
    }

    val deferredOffers = async(Dispatchers.IO) {
        try { apiService.fetchOffers() }
        catch (e: Exception) { analyticsDao.getOffers() }
    }

    val applications = deferredApplications.await()
    val offers = deferredOffers.await()

    val metrics = calculateMetrics(applications, offers)
    _analyticsState.value = AnalyticsUiState.Success(metrics)
}
```

**Pattern 2 — Dual `async(Dispatchers.IO)` for parallel document upload + Room write (Isabella Lozano):**

```kotlin
// app/src/main/java/com/example/goatly/ui/payment/PaymentDocumentsViewModel.kt
// Isabella — Sprint 4: Multi-threading — 2 async(Dispatchers.IO) in parallel
// Coroutine 1: uploads RUT + cedula to Supabase Storage via backend
// Coroutine 2: persists daviplata + phone to Room
// Total time = max(t_upload, t_roomWrite) instead of t_upload + t_roomWrite

val saveTextAsync = async(Dispatchers.IO) {
    Log.d("GOATLY_MT", "Coroutine 2 START: saving text to Room userId=$userId")
    val entity = PaymentInfoEntity(
        userId = userId,
        daviplata = daviplata.trim(),
        phone = phone.trim(),
        rutUrl = current?.rutUrl,
        cedulaUrl = current?.cedulaUrl
    )
    db.paymentInfoDao().insertOrReplace(entity)
    Log.d("GOATLY_MT", "Coroutine 2 DONE: text saved to Room")
    entity
}

val uploadFilesAsync = async(Dispatchers.IO) {
    Log.d("GOATLY_MT", "Coroutine 1 START: uploading files userId=$userId")
    var rutUrl: String? = null
    var rutPending = false
    if (rutUri != null) {
        try {
            val result = api.uploadRut("Bearer $token", buildMultipartPart(context, rutUri, "file"))
            rutUrl = result.rutUrl
            Log.d("GOATLY_MT", "Coroutine 1 — RUT upload SUCCESS")
        } catch (e: IOException) {
            rutPending = true
            Log.d("GOATLY_EVC", "Coroutine 1 — RUT upload PENDING (no network)")
        }
    }
    // same pattern for cedula
    Log.d("GOATLY_MT", "Coroutine 1 DONE")
}

val savedEntity = saveTextAsync.await()
val uploadResult = uploadFilesAsync.await()
// withContext(Dispatchers.Main) updates UI when both coroutines complete
```

**Pattern 3 — DataStore atomic writes for savings goals (Nicolás Torres):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/UserPreferences.kt
suspend fun setSavingsGoal(amount: Double, currency: String) {
    dataStore.edit { preferences ->
        preferences[SAVINGS_GOAL_AMOUNT] = amount
        preferences[SAVINGS_GOAL_CURRENCY] = currency
    }
}
```

**Threading model summary — Kotlin Sprint 4:**

| Pattern | Feature | Purpose | Implemented By |
|---|---|---|---|
| `async(Dispatchers.IO)` + `await` (dual parallel) | Analytics Dashboard (apps + offers) | Parallel fetch — time = max(t_apps, t_offers) instead of sum | Nicolás Torres |
| Room query on `Dispatchers.IO` | Offline fallback in analytics VM | Non-blocking database read without blocking UI thread | Nicolás Torres |
| DataStore (atomic transactions) | Savings goal persistence | Typed, encrypted, atomic preference updates across app lifecycle | Nicolás Torres |
| `async(Dispatchers.IO)` + `await` (dual parallel) | PaymentDocumentsScreen save | Parallel upload + Room write — time = max(t_upload, t_write) | Isabella Lozano |
| `combine()` + `distinctUntilChanged()` | HomeViewModel filter recomputation | Eliminates redundant applyFilters() calls when inputs have not changed | Isabella Lozano |
| Calendar event queries on `Dispatchers.IO` | Timeline date grouping and conflict detection | Efficient Room queries for date-based filtering | Nicolás Torres |
| [S4] [Pattern name] | [Feature] | [Purpose] | Andrés Cárdenas |

---

#### Caching Strategy — Kotlin

Sprint 4 applies a **3-tier cache stack** to all new features.

**Cache stack (Kotlin Student App):**

| Layer | Technology | Latency | Persistence | Applied To |
|---|---|---|---|---|
| 1 | In-memory singleton (TTL validation) | ~μs | Session only | PaymentInfoCache (TTL 10 min), OfferCache (TTL 5 min), ApplicationsViewModel in-memory cache |
| 2 | Room (SQLite) | ~ms | Across restarts | Applications, offers, payment info, analytics snapshots |
| 3 | FastAPI backend (HTTP) | ~s | Source of truth | Real-time data fetch on cache miss |

**Cache-first read pattern — PaymentInfoCache (Isabella Lozano):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/PaymentInfoCache.kt
// Isabella — Sprint 4: Caching — PaymentInfoCache singleton, TTL 10 min
// Fallback chain: PaymentInfoCache (RAM) → Room (payment_info table) → backend (GET /users/me)

object PaymentInfoCache {
    private const val TTL_MS = 10 * 60 * 1000L
    private var cachedData: PaymentInfoEntity? = null
    private var cachedAt: Long = 0L

    fun get(userId: Int): PaymentInfoEntity? {
        val data = cachedData ?: return null
        if (data.userId != userId) {
            Log.d("GOATLY_LRU", "PaymentInfoCache MISS — userId mismatch")
            return null
        }
        val age = System.currentTimeMillis() - cachedAt
        return if (age < TTL_MS) {
            Log.d("GOATLY_LRU", "PaymentInfoCache HIT — age=${age}ms userId=$userId")
            data
        } else {
            Log.d("GOATLY_LRU", "PaymentInfoCache MISS — expired age=${age}ms")
            null
        }
    }

    fun put(data: PaymentInfoEntity) {
        cachedData = data
        cachedAt = System.currentTimeMillis()
        Log.d("GOATLY_LRU", "PaymentInfoCache PUT — userId=${data.userId}")
    }

    fun invalidate() {
        cachedData = null
        cachedAt = 0L
        Log.d("GOATLY_LRU", "PaymentInfoCache INVALIDATED")
    }
}
```

**Cache-first read pattern — BQ18 Analytics (Nicolás Torres):**

```kotlin
// app/src/main/java/com/example/goatly/ui/analytics/AnalyticsViewModel.kt
suspend fun getAnalyticsWithCache(): AnalyticsMetrics {
    val now = System.currentTimeMillis()
    val cacheAgeMinutes = (now - _lastAnalyticsFetch.value) / (60 * 1000)

    if (cacheAgeMinutes < 5 && _cachedAnalytics != null) {
        return _cachedAnalytics!!
    }

    val roomData = analyticsDao.getCachedAnalytics()
    if (roomData != null && cacheAgeMinutes < 60) {
        _cachedAnalytics = roomData
        return roomData
    }

    val analytics = loadAnalyticsData()
    analyticsDao.insertAnalytics(analytics)
    _cachedAnalytics = analytics
    _lastAnalyticsFetch.value = now
    return analytics
}
```

---

# New Sprint 4 Features — Detail

## Flutter — Staff App

### v. [S4] Application Status Distribution Dashboard — BQ16 (David Hernandez)

**Description:** A new analytics screen answering: *"What is the distribution of application statuses (pending, accepted, rejected) across all offers this semester?"*

Displays a donut chart with counts and percentages per status, plus a per-offer breakdown table. Allows staff to identify bottlenecks in the review pipeline.

**Backend endpoint:** `GET /analytics/status-distribution?semester=2026-10`

```python
# app/routers/analytics.py
@router.get("/analytics/status-distribution")
def get_status_distribution(semester: str, db: Session = Depends(get_db)):
    results = (
        db.query(Application.status, func.count(Application.id).label("count"))
        .join(Offer, Application.offer_id == Offer.id)
        .filter(Offer.semester == semester)
        .group_by(Application.status)
        .all()
    )
    total = sum(r.count for r in results)
    return [
        {"status": r.status, "count": r.count,
         "percentage": round(r.count / total * 100, 1) if total else 0}
        for r in results
    ]
```

**Multi-threading:** Fetched in parallel with BQ11 and BQ15 via `Future.wait`.

**Eventual Connectivity:** Cache-first with yellow offline banner.

**Caching:** LRU (session) → Hive → `shared_preferences`.

**New view:** `ApplicationStatusDistributionScreen` — distinct from all Sprint 2 and Sprint 3 screens.

---

### w. [S4] Offer Lifecycle Analytics Screen — BQ15 (Santiago Reyes)

**Description:** A new analytics screen answering: *"What is the average number of days a job offer remains open before being closed or filled?"*

Displays average, minimum, and maximum open duration, plus a histogram of duration distribution buckets (0–7 days, 8–14 days, 15–30 days, 30+ days).

**Backend endpoint:** `GET /analytics/offer-lifecycle`

```python
# app/routers/analytics.py
@router.get("/analytics/offer-lifecycle")
def get_offer_lifecycle(db: Session = Depends(get_db)):
    offers = (
        db.query(Offer)
        .filter(Offer.closed_at.isnot(None))
        .all()
    )
    durations = [(o.closed_at - o.created_at).days for o in offers]
    if not durations:
        return {"averageDays": 0, "minDays": 0, "maxDays": 0, "totalOffers": 0}
    return {
        "averageDays": round(sum(durations) / len(durations), 1),
        "minDays": min(durations),
        "maxDays": max(durations),
        "totalOffers": len(durations),
    }
```

**Multi-threading:** `compute` (Dart isolate) for the statistical computation on the client side; `Future.wait` for parallel fetch alongside BQ16 and BQ17.

**Eventual Connectivity:** Cache-first — LRU → Hive → `shared_preferences` → empty state with retry button.

**Caching:** Full 4-tier stack.

**New view:** `OfferLifecycleScreen` — distinct from all Sprint 2 and Sprint 3 screens.

---

### x. [S4] Staff Activity Leaderboard — BQ17 (Guillermo Hernández)

**Description:** A new analytics screen answering: *"Which staff members have the highest offer-creation rate in the last 30 days?"*

**Backend endpoint:** `GET /analytics/staff-activity?days=30`

```python
# app/routers/analytics.py
@router.get("/analytics/staff-activity")
def get_staff_activity(days: int = 30, db: Session = Depends(get_db)):
    cutoff = datetime.utcnow() - timedelta(days=days)
    results = (
        db.query(User.name, func.count(Offer.id).label("offers_created"))
        .join(Offer, Offer.created_by == User.id)
        .filter(Offer.created_at >= cutoff)
        .group_by(User.id, User.name)
        .order_by(func.count(Offer.id).desc())
        .limit(10)
        .all()
    )
    return [{"name": r.name, "offersCreated": r.offers_created} for r in results]
```

**Multi-threading:** `Future.wait` in parallel with BQ15 and BQ16.

**Eventual Connectivity:** Cache-first with timestamp label.

**Caching:** LRU → Hive → `shared_preferences`.

**New view:** `StaffActivityLeaderboardScreen` — distinct from all Sprint 2 and Sprint 3 screens.

---

## Kotlin — Student App

### a. [S4] Occasional Job Analytics Dashboard — BQ18 (Nicolás Torres)

**Description:** A new financial analytics screen answering: *"What are my earnings broken down by category, and how am I progressing towards my savings goal?"*

Displays a hero card with total earnings, hours worked, and computed hourly rate. Includes a savings goal tracker with editable target (persisted via DataStore). Shows earnings distribution by job category with animated horizontal bars.

**Backend endpoint:** `GET /analytics/student?userId=<id>` (parallel with offers fetch)

```python
# app/routers/analytics.py
@router.get("/analytics/student")
def get_student_analytics(userId: str, db: Session = Depends(get_db)):
    applications = (
        db.query(Application)
        .filter(Application.student_id == userId, Application.status == "accepted")
        .all()
    )
    by_category = defaultdict(lambda: {"earnings": 0, "hours": 0})
    for app in applications:
        offer = app.offer
        by_category[offer.category]["earnings"] += offer.valueCop or 0
        by_category[offer.category]["hours"] += offer.durationHours or 0

    return {
        "totalEarnings": sum(c["earnings"] for c in by_category.values()),
        "totalHours": sum(c["hours"] for c in by_category.values()),
        "byCategory": {cat: data for cat, data in by_category.items()}
    }
```

**Multi-threading:** Dual `async(Dispatchers.IO)` — applications and offers fetched in parallel. Room fallback queries also use `Dispatchers.IO`.

**Eventual Connectivity:** Cache-first with WifiOff banner. Room-persisted analytics snapshots serve offline; background refresh silently updates on reconnect.

**Caching:** 5-minute TTL in-memory validation → Room persistence → network fetch on miss.

**New view:** `OccasionalJobAnalyticsScreen`

---

### b. [S4] Job Calendar with Timeline & Conflict Detection (Nicolás Torres)

**Description:** A new calendar view answering: *"When are my scheduled job shifts, and are there any time conflicts?"*

Transforms a flat application list into a timeline-based calendar grouped by date. Includes conflict detection algorithm that identifies overlapping time slots.

**Backend endpoint:** `GET /calendar/student?userId=<id>&startDate=<date>&endDate=<date>`

```python
# app/routers/calendar.py
@router.get("/calendar/student")
def get_student_calendar(userId: str, startDate: str, endDate: str, db: Session = Depends(get_db)):
    events = (
        db.query(Offer)
        .join(Application, Application.offer_id == Offer.id)
        .filter(
            Application.student_id == userId,
            Application.status == "accepted",
            Offer.start_date >= startDate,
            Offer.end_date <= endDate
        )
        .all()
    )
    return [{"id": e.id, "title": e.title, "startTime": e.start_time, "endTime": e.end_time, "date": e.start_date} for e in events]
```

**Multi-threading:** Parallel `async(Dispatchers.IO)` for applications and offers fetch. Calendar event queries on Room use `Dispatchers.IO` for date grouping.

**Eventual Connectivity:** Cache-first from Room. EVC banner displays "Sin conexión — datos guardados" when offline.

**Caching:** 5-minute TTL in-memory check → Room query → network fetch on miss.

**New view:** `JobCalendarScreen`

---

### c. [S4] Payment Documents Upload — Isabella Lozano

**Description:** A new screen allowing students to upload the documents required to receive payment for accepted occasional jobs: RUT vigente (PDF or image), cédula de ciudadanía (PDF or image), Daviplata account number, and phone number. Accessible from `StudentProfileScreen` via the "Documentos" button.

Text fields (Daviplata, phone) are always persisted in Room regardless of network state. File uploads (RUT, cédula) are sent to Supabase Storage via the backend. If the network is unavailable at upload time, the fields are marked as `pendingUploadRut = true` / `pendingUploadCedula = true` in Room and a yellow offline banner is displayed.

**Backend endpoints:**

```python
# app/routers/users.py — Isabella Sprint 4

# POST /users/me/rut
# Uploads RUT document (PDF or image) to Supabase Storage bucket "Documents".
# Allowed MIME types: image/jpeg, image/png, image/jpg, application/pdf.
# Saves public URL in users.rut_url. Deletes previous file if one exists.

# DELETE /users/me/rut
# Removes RUT file from Supabase Storage and clears users.rut_url.

# POST /users/me/cedula
# Uploads cedula document (PDF or image) to Supabase Storage bucket "Documents".
# Saves public URL in users.cedula_url. Deletes previous file if one exists.

# DELETE /users/me/cedula
# Removes cedula file from Supabase Storage and clears users.cedula_url.

# Migration: columns rut_url VARCHAR(500) and cedula_url VARCHAR(500)
# added to users table via Alembic migration e378ec0005ff_add_payment_documents.py
```

**Multi-threading:** `savePaymentDocuments()` in `PaymentDocumentsViewModel` launches 2 `async(Dispatchers.IO)` coroutines in parallel:

```kotlin
// app/src/main/java/com/example/goatly/ui/payment/PaymentDocumentsViewModel.kt
// Isabella — Sprint 4: Multi-threading — 2 async(Dispatchers.IO) in parallel

val saveTextAsync = async(Dispatchers.IO) {
    Log.d("GOATLY_MT", "Coroutine 2 START: saving text to Room userId=$userId")
    db.paymentInfoDao().insertOrReplace(entity)
    Log.d("GOATLY_MT", "Coroutine 2 DONE: text saved to Room")
    entity
}

val uploadFilesAsync = async(Dispatchers.IO) {
    Log.d("GOATLY_MT", "Coroutine 1 START: uploading files userId=$userId")
    if (rutUri != null) {
        try {
            val result = api.uploadRut("Bearer $token", buildMultipartPart(context, rutUri, "file"))
            rutUrl = result.rutUrl
            Log.d("GOATLY_MT", "Coroutine 1 — RUT upload SUCCESS url=$rutUrl")
        } catch (e: IOException) {
            rutPending = true
            Log.d("GOATLY_EVC", "Coroutine 1 — RUT upload PENDING (no network)")
        }
    }
    if (cedulaUri != null) {
        try {
            val result = api.uploadCedula("Bearer $token", buildMultipartPart(context, cedulaUri, "file"))
            cedulaUrl = result.cedulaUrl
            Log.d("GOATLY_MT", "Coroutine 1 — cedula upload SUCCESS url=$cedulaUrl")
        } catch (e: IOException) {
            cedulaPending = true
            Log.d("GOATLY_EVC", "Coroutine 1 — cedula upload PENDING (no network)")
        }
    }
    Log.d("GOATLY_MT", "Coroutine 1 DONE")
}

val savedEntity = saveTextAsync.await()
val (rutUrl, cedulaUrl, pending) = uploadFilesAsync.await()
// withContext(Dispatchers.Main) updates UI when both coroutines complete
```

Total time = max(t_upload, t_roomWrite) instead of t_upload + t_roomWrite.

**Eventual Connectivity:** If upload fails due to `IOException`, `pendingUploadRut` and/or `pendingUploadCedula` are set to `true` in `PaymentInfoEntity`. A yellow WifiOff banner is shown: "Sin conexión — el texto se guardó. Los archivos se subirán cuando haya red." Text fields are always saved to Room. Logcat tag: `GOATLY_EVC`.

**Caching:** `PaymentInfoCache` singleton with TTL of 10 minutes. Fallback chain: `PaymentInfoCache` (RAM, ~μs) → Room `payment_info` table (~ms) → backend `GET /users/me` (~s). Logcat tag: `GOATLY_LRU`.

**New view:** `PaymentDocumentsScreen` — `app/src/main/java/com/example/goatly/ui/payment/PaymentDocumentsScreen.kt`

---

### d. [S4] Application History — BQ19 — Isabella Lozano

**Description:** A new screen answering: *"What is the history of my application statuses over time?"* Displays a bar chart grouped by date showing inscriptions, accepted, and rejected applications per day, plus a summary card at the top with total, accepted, pending, and rejected counts. Data is sourced from `GET /applications/my` (existing endpoint) already loaded in `ApplicationsViewModel`. No new backend endpoint required.

**Backend endpoint:** `GET /applications/my` (existing — returns applications with `created_at`, `status`, and nested `offer.title`)

**Multi-threading:** Reuses `ApplicationsViewModel` which already uses `async(Dispatchers.IO)` for parallel fetching of applications, top offers, and semester averages. `ApplicationHistoryScreen` sorts the list by `createdAt` descending using a `remember(uiState)` block — lightweight O(n log n) sort on an already-loaded list.

**Eventual Connectivity:** Fully served by `ApplicationsViewModel`'s offline fallback chain: in-memory `_allApplicationsCache` → Room `ApplicationDao` → empty state with error message. When offline, a yellow WifiOff banner is displayed: "Sin conexión — mostrando datos guardados". Logcat tag: `GOATLY_EVC`.

**Caching:** Reuses `ApplicationsViewModel`'s in-memory `_allApplicationsCache` (session) and Room `ApplicationDao` (cross-session). No additional cache layer needed.

**New view:** `ApplicationHistoryScreen` — `app/src/main/java/com/example/goatly/ui/payment/ApplicationHistoryScreen.kt`

---

### e. [S4] Job Rating Submission — BQ20 — Andrés Cárdenas

**Description:** A new screen (`JobRatingScreen`) that allows students to rate a completed job across four dimensions: overall rating, punctuality, quality, and attitude. Accessible from `ApplicationDetailScreen` via the "⭐ Calificar este trabajo" button, which appears only when `isCompleted == true` and `rating == null`. Also displays BQ20: the student's average performance breakdown across all rated jobs, computed directly from Room without a network call.

**Backend endpoint:** `POST /applications/{applicationId}/rate`

```python
# app/routers/applications.py
@router.post("/applications/{application_id}/rate")
def rate_application(
    application_id: int,
    request: RateApplicationRequest,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    application = db.query(Application).filter(
        Application.id == application_id,
        Application.student_id == current_user.id
    ).first()
    if not application:
        raise HTTPException(status_code=404, detail="Application not found")
    application.rating = request.rating
    application.rating_feedback = request.rating_feedback
    application.rating_punctuality = request.rating_punctuality
    application.rating_quality = request.rating_quality
    application.rating_attitude = request.rating_attitude
    db.commit()
    db.refresh(application)
    return application
```

**Multi-threading:** `RatingViewModel.submitRating()` launches 2 `async(Dispatchers.IO)` coroutines inside a `coroutineScope`:

```kotlin
// app/src/main/java/com/example/goatly/ui/rating/RatingViewModel.kt
// Andrés — Sprint 4: Multi-threading
coroutineScope {
    val networkJob = async { api.rateApplication(token, applicationId, request) }
    val localJob   = async { dao.updateRating(..., status = "SYNCED") }
    networkJob.await()
    localJob.await()
    // Total time = max(t_network, t_room) instead of t_network + t_room
}
```

**Eventual Connectivity:** If no network is available, rating is saved to Room with `ratingStatus = "PENDING_UPLOAD"`. Yellow offline banner displayed. `ConnectivityMonitor` automatically calls `syncPendingRatings()` when connectivity is restored. Logcat tag: `GOATLY_RATING`.

**Caching:** After a successful rating submission, `_ratingSubmitted.tryEmit(Unit)` signals `ApplicationsViewModel` to invalidate its in-memory cache and reload. The BQ20 panel reads directly from Room via `ApplicationDao.getRatingBreakdown()`.

**New view:** `JobRatingScreen` — `app/src/main/java/com/example/goatly/ui/rating/JobRatingScreen.kt`

---

# Summary Tables

## All Business Questions — Flutter (Sprint 2 + 3 + 4)

| BQ | Question | Sprint | Implemented By |
|---|---|---|---|
| BQ2 | Average GPA of applicants per offer | Sprint 2 | Guillermo Hernández |
| BQ3 | Acceptance rate per offer | Sprint 2 | David Hernandez |
| BQ6 | Applicant academic profiles per offer | Sprint 2 | Santiago Reyes |
| BQ7 | Average days to first application | Sprint 3 | Santiago Reyes |
| BQ9 | Percentage of applicants with GPA ≥ 4.0 | Sprint 3 | David Hernandez |
| BQ10 | Average applications per student per semester | Sprint 3 | Guillermo Hernández |
| BQ15 | Average days an offer remains open | Sprint 4 | Santiago Reyes |
| BQ16 | Application status distribution this semester | Sprint 4 | David Hernandez |
| BQ17 | Staff offer-creation leaderboard (last 30 days) | Sprint 4 | Guillermo Hernández |

## All Business Questions — Kotlin (Sprint 2 + 3 + 4)

| BQ | Question | Sprint | Implemented By |
|---|---|---|---|
| BQ1 | Application status breakdown (pending, accepted, rejected) | Sprint 2 | Nicolás Torres |
| BQ4 | Job offers with the highest number of applications | Sprint 2 | Andrés Cárdenas |
| BQ5 | Most common academic program among registered students | Sprint 2 | Isabella Lozano |
| BQ12 | Average GPA of students who applied to this offer | Sprint 3 | Isabella Lozano |
| BQ13 | Student average rating breakdown by dimension | Sprint 3 | Nicolás Torres |
| BQ14 | Applications per student per semester | Sprint 3 | Andrés Cárdenas |
| BQ18 | Earnings breakdown by category and savings goal tracking | Sprint 4 | Nicolás Torres |
| BQ19 | History of application statuses over time | Sprint 4 | Isabella Lozano |
| [S4] [BQ] | [Question] | Sprint 4 | Andrés Cárdenas |

## All New Views — Flutter Sprint 4

| View | Implemented By |
|---|---|
| `ApplicationStatusDistributionScreen` | David Hernandez |
| `OfferLifecycleScreen` | Santiago Reyes |
| `StaffActivityLeaderboardScreen` | Guillermo Hernández |

## All New Views — Kotlin Sprint 4

| View | Implemented By |
|---|---|
| `OccasionalJobAnalyticsScreen` | Nicolás Torres |
| `JobCalendarScreen` | Nicolás Torres |
| `PaymentDocumentsScreen` | Isabella Lozano |
| `ApplicationHistoryScreen` | Isabella Lozano |
| `[S4] [View name]` | Andrés Cárdenas |

## Strategies Summary — Flutter Sprint 4

| Strategy | Implementation | Sprint introduced |
|---|---|---|
| **Eventual Connectivity** | `ConnectivityService` Stream + `pending_operations` FIFO queue (`shared_preferences`) + `SyncService` background flush | S2 → extended S4 |
| **Local Storage** | 5-tier: `flutter_secure_storage` → `sqflite` → `shared_preferences` → Hive → LRU (RAM) | S2 → extended S4 |
| **Multi-threading** | `async`/`await`, `Future.wait` (parallel fetch + parallel cache write), `compute` (Dart isolate), `Timer` debounce, fire-and-forget | S3 → extended S4 |
| **Caching** | 4-tier cache-first: LRU (~μs) → Hive (~ms) → `shared_preferences` (~ms) → FastAPI backend (~s) | S2 → extended S4 |

## Strategies Summary — Kotlin Sprint 4

| Strategy | Implementation | Sprint introduced |
|---|---|---|
| **Eventual Connectivity** | WifiOff icon banner + cache-first Room persistence. Text data always saved to Room offline. File uploads marked as pending (pendingUploadRut/pendingUploadCedula) and retried on reconnect. ApplicationsViewModel serves cached data from Room when offline. | S2 → extended S4 |
| **Local Storage** | 2-tier: Room (GoatlyDatabase v2 — offers, applications, payment_info, analytics snapshots, calendar events) + DataStore (typed Proto preferences: language, dark mode, savings goals). Migration MIGRATION_1_2 adds payment_info table. | S2 → extended S4 |
| **Multi-threading** | `async(Dispatchers.IO)` for parallel network/DB operations. PaymentDocumentsViewModel: 2 parallel coroutines (upload + Room write). HomeViewModel: `combine()` + `distinctUntilChanged()` eliminates redundant filter recomputations. ApplicationsViewModel: triple parallel async for apps + top offers + semester averages. | S2 → extended S4 |
| **Caching** | 3-tier: in-memory singleton TTL validation (PaymentInfoCache 10 min, OfferCache 5 min) → Room persistence (across restarts) → FastAPI backend (source of truth). Cache-first reads with silent background refresh on reconnect. | S2 → extended S4 |


## Ethics Video

Link: https://www.youtube.com/watch?v=GCJj2DmBCAM
