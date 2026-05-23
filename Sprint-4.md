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
| **BQ17** | Which staff members have the highest offer-creation rate in the last 30 days? | Type 3 | A feature-analysis question that measures platform adoption on the staff side. A low rate indicates friction in the offer-creation flow or disengagement. Allows the product team to prioritize UX improvements and detect inactive publishers. Served by `GET /analytics/staff-activity?days=30` on the FastAPI backend, which counts offers created per staff member within the rolling window and returns a ranked list. | Guillermo Hernández | Flutter | **Sprint 4** |
| **BQ18** | What are my earnings broken down by category, and how am I progressing towards my savings goal? | Type 2 | Allows students to analyze their earnings by job category and track savings goals for financial planning. Data aggregated from applications table grouped by offer category and stored in DataStore. | Nicolás Torres | Kotlin | **Sprint 4** |
| **BQ19** | What is the history of my application statuses over time? | Type 2 | Allows students to track the chronological progression of their job applications, identifying patterns in acceptance and rejection over time. Computed from GET /applications/my (existing endpoint) sorted by created_at descending. Displayed in ApplicationHistoryScreen with status chips and a summary card showing total, accepted, pending, and rejected counts. | Isabella Lozano | Kotlin | **Sprint 4** |
| **BQ20** | What is my average performance rating broken down by dimension (overall, punctuality, quality, attitude) across all completed jobs? | Type 2 | Allows students to understand their strengths and areas for improvement based on staff evaluations. Computed directly from Room (ApplicationEntity) using SQL AVG queries grouped by rating dimension. No network call required — data is always available offline. Visualized in JobRatingScreen with star bars and numeric averages per dimension. | Andrés Cárdenas | Kotlin | **Sprint 4** |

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
| **3. Redundant recomposition of apps/stats derivations in MyApplicationsScreen — Andrés Cárdenas** | **Objective:** Eliminate redundant recomputations of `apps` and `stats` derived values on every recomposition of `MyApplicationsScreen`, by wrapping them in `derivedStateOf` so they only recompute when their upstream state (`uiState`, `searchQuery`, `filteredApplications`) actually changes. | 1. Open `MyApplicationsScreen` in Android Studio CPU Profiler. 2. Start CPU recording (Callstack Sample). 3. Navigate to "Mis aplicaciones" and rapidly toggle filter chips and type in the search bar for 10 seconds. 4. Stop recording and capture the CPU flame chart — observe repeated `MyApplicationsScreen` recomposition blocks. 5. Apply `derivedStateOf` optimization. 6. Repeat identical interactions and compare flame chart — observe reduced recomposition frequency. |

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

> 📸 **[Insert Android Studio Profiler screenshot BEFORE here]**
>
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

>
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
    val now = Date()
    var result = allOffers
    if (onlyUpcoming) result = result.filter { it.dateTime.after(now) }
    if (cat != null) result = result.filter { it.category == cat }
    if (!filter.showRemote) result = result.filter { it.isOnSite }
    _offers.value = result
}
```

**Result:** The CPU flame chart after optimization shows significantly fewer processing events during the same interaction sequence. Tapping the same category chip multiple times no longer triggers recomputation — `distinctUntilChanged()` suppresses the downstream `collect` when the combined flow value is identical to the previous emission.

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
// Before: apps and stats were recomputed on every recomposition of MyApplicationsScreen,
// regardless of whether uiState, searchQuery, or filteredApplications had changed.
// After: derivedStateOf memoizes the computation and only re-executes it when its
// upstream inputs (uiState, searchQuery, filteredApplications) actually change value.
// This eliminates redundant work on recompositions triggered by unrelated state changes
// (e.g., isOffline toggling, ratingStats updating).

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


> After applying `derivedStateOf`, the CPU flame chart shows that `apps` and `stats` derivations no longer appear in every recomposition cycle. Recompositions triggered by `isOffline` or `ratingStats` state changes no longer re-execute the list derivation logic. The flame chart shows fewer and shorter recomposition blocks for `MyApplicationsScreen`, with the derivation work consolidated only to frames where `uiState`, `searchQuery`, or `filteredApplications` actually changed.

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
    _apiService.fetchOfferLifecycleData(),
    _apiService.fetchStatusDistribution(),
    _apiService.fetchStaffActivityLeaderboard(),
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
Future<OfferLifecycleStats> computeLifecycleStats(List<Map<String, dynamic>> rawOffers) async {
  return await compute(_calculateStats, rawOffers);
}
```

**Threading model summary — Flutter Sprint 4:**

| Pattern | Feature | Purpose | Implemented By |
|---|---|---|---|
| `Future.wait` (3-way parallel) | Analytics Hub (BQ15 + BQ16 + BQ17) | Concurrent fetch | All three members |
| `compute` (Dart Isolate) | BQ15 — lifecycle statistics | CPU-intensive computation off UI thread | Santiago Reyes |
| `Future.wait` (3-way parallel) | Cache write after fetch | Write 3 caches simultaneously | All three members |
| `Timer` debounce (500 ms) | Application Search | Reduce rebuilds during text input | Guillermo Hernández |
| Fire-and-forget background | Offer list & analytics refresh | Silent background update | Santiago Reyes |
| `async`/`await` + `ConnectivityService` Stream | Pending-queue sync | Real-time network detection + FIFO queue flush | David Hernandez |

---

#### Caching Strategy — Flutter

| Layer | Technology | Latency | Persistence | Applied To |
|---|---|---|---|---|
| 1 | LRU in-memory (`LinkedHashMap`, cap=10) | ~μs | Session only | All analytics endpoints |
| 2 | Hive (`analytics_box`) | ~ms | Across restarts | All analytics payloads |
| 3 | `shared_preferences` (JSON) | ~ms | Across restarts | Offer lists, applicant lists, analytics |
| 4 | FastAPI backend (PostgreSQL/Supabase) | ~s | Source of truth | Everything |

---

## Kotlin — Student App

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
| **t. [S4] Payment Documents Upload** | ✅ | ✅ (Room — PaymentInfoEntity) | ✅ (2 async(Dispatchers.IO) in parallel) | ✅ (PaymentInfoCache singleton, TTL 10 min) | **Sprint 4** |
| **u. [S4] Application History — BQ19** | ✅ | ✅ (Room via ApplicationsViewModel fallback) | ✅ (Dispatchers.IO via ApplicationsViewModel) | ✅ (ApplicationsViewModel in-memory cache) | **Sprint 4** |
| **v. [S4] Job Rating Submission — BQ20** | ✅ | ✅ (Room — ratingStatus: PENDING_UPLOAD / SYNCED) | ✅ (2 async(Dispatchers.IO) in parallel: network POST + Room write) | ✅ (ApplicationsCache invalidated on successful rating) | **Sprint 4** |

---

### New Sprint 4 Views — Kotlin

| View | Implemented By | Sprint |
|---|---|---|
| `OccasionalJobAnalyticsScreen` | Nicolás Torres | Sprint 4 |
| `JobCalendarScreen` | Nicolás Torres | Sprint 4 |
| `PaymentDocumentsScreen` | Isabella Lozano | Sprint 4 |
| `ApplicationHistoryScreen` | Isabella Lozano | Sprint 4 |
| `JobRatingScreen` | Andrés Cárdenas | Sprint 4 |

---

### Technical Implementation Details — Kotlin

#### Eventual Connectivity Strategy

The Kotlin Student App implements an **offline-aware, cache-first architecture** with Room database persistence and fallback to local data.

**Sprint 4 features — connectivity strategy:**

| Feature | Offline Scenario | Strategy |
|---|---|---|
| BQ18 — Occasional Job Analytics | Student opens analytics dashboard offline | Cache-first: serve last Room payload with offline banner + timestamps |
| Job Calendar | Student opens calendar without connectivity | Cache-first: serve locally stored events from Room |
| Payment Documents Upload | Student opens PaymentDocumentsScreen offline | Text fields always saved to Room. Files marked pendingUploadRut/pendingUploadCedula = true. Yellow WifiOff banner displayed. |
| Application History | Student opens ApplicationHistoryScreen offline | Cache-first: ApplicationsViewModel serves data from in-memory cache or Room. |
| Job Rating Submission — BQ20 | Student submits rating without connectivity | Rating saved to Room with `ratingStatus = "PENDING_UPLOAD"`. Yellow offline banner shown. `ConnectivityMonitor` retries sync automatically when network returns. |

**Quality Scenario — JobRatingScreen offline:**

| Attribute | Detail |
|---|---|
| Scenario Name | Student submits a job rating in `JobRatingScreen` without internet connectivity |
| Quality Attributes | Eventual connectivity, offline usability, data persistence |
| App Status & Context | Student navigates to `JobRatingScreen` from `ApplicationDetailScreen` for a completed job. No network connectivity available. |
| Change in Context | Network is unavailable when the student taps "Guardar (sin conexión)". |
| Systemic Reaction | `RatingViewModel.submitRating()` detects no network via `ConnectivityManager`. Rating is persisted to Room via `ApplicationDao.updateRating()` with `ratingStatus = "PENDING_UPLOAD"`. Yellow offline banner is shown: "Sin conexión. Tu calificación se guardará localmente y se sincronizará cuando vuelva la red." `ConnectivityMonitor` registered in `MainActivity.onCreate()` fires `syncPendingRatings()` automatically when connectivity is restored, sending all `PENDING_UPLOAD` entries to `POST /applications/{id}/rate` and updating their status to `"SYNCED"`. Logcat tag: `GOATLY_RATING`. |

---

#### Local Storage Strategy — Kotlin

| Tier | Technology | Purpose | Latency |
|---|---|---|---|
| 1 | Room (SQLite) — `GoatlyDatabase` + `AppDatabase` | Offers, applications (with ratingStatus), payment document metadata | ~ms |
| 2 | DataStore (Proto) | User preferences (language, dark mode, savings goals) | ~ms |
| 3 | SharedPreferences | JWT tokens, user profile cache, pending calendar events queue | ~ms |

**New tables / fields added in Sprint 4:**

| Table / Key | Content | Feature |
|---|---|---|
| `payment_info` (Room) | userId, daviplata, phone, rutUrl, cedulaUrl, pendingUploadRut, pendingUploadCedula | PaymentDocumentsScreen — Isabella |
| `analytics_cache` (Room) | Cached earnings data with timestamp | BQ18 — Nicolás |
| `calendar_events` (Room) | Job events with start/end times | Job Calendar — Nicolás |
| `user_goals` (DataStore) | Savings goal target amount and currency | BQ18 — Nicolás |
| `ratingStatus` (Room — `applications` table) | `null` / `"PENDING_UPLOAD"` / `"SYNCED"` — tracks sync state of student ratings | Job Rating — Andrés |

**CRUD operations — ratingStatus (Andrés Cárdenas):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/db/ApplicationDao.kt
// Andrés — Sprint 4: Local Storage

// Write rating with sync status
@Query("""
    UPDATE applications
    SET rating = :rating, ratingFeedback = :feedback,
        ratingPunctuality = :punctuality, ratingQuality = :quality,
        ratingAttitude = :attitude, ratingStatus = :status
    WHERE id = :applicationId
""")
suspend fun updateRating(
    applicationId: String, rating: Float, feedback: String,
    punctuality: Float, quality: Float, attitude: Float, status: String
)

// Read all pending for EVC sync
@Query("SELECT * FROM applications WHERE ratingStatus = 'PENDING_UPLOAD'")
suspend fun getPendingRatings(): List<ApplicationEntity>

// BQ20 — aggregate rating breakdown
@Query("""
    SELECT AVG(rating) as avgOverall, AVG(ratingPunctuality) as avgPunctuality,
           AVG(ratingQuality) as avgQuality, AVG(ratingAttitude) as avgAttitude,
           COUNT(*) as ratedCount
    FROM applications WHERE isCompleted = 1 AND rating IS NOT NULL
""")
suspend fun getRatingBreakdown(): RatingBreakdown?
```

**Room Migration 1→2 (Andrés Cárdenas):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/db/AppDatabase.kt
// Andrés — Sprint 4: Migration 1→2 — adds ratingStatus column
private val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(database: SupportSQLiteDatabase) {
        database.execSQL(
            "ALTER TABLE applications ADD COLUMN ratingStatus TEXT DEFAULT NULL"
        )
    }
}
```

---

#### Multi-Threading Strategy — Kotlin

**Pattern 1 — Dual `async(Dispatchers.IO)` for parallel analytics fetch (Nicolás Torres):**

```kotlin
suspend fun loadAnalyticsData() = coroutineScope {
    val deferredApplications = async(Dispatchers.IO) { ... }
    val deferredOffers = async(Dispatchers.IO) { ... }
    val applications = deferredApplications.await()
    val offers = deferredOffers.await()
}
```

**Pattern 2 — Dual `async(Dispatchers.IO)` for parallel document upload + Room write (Isabella Lozano):**

Already documented above.

**Pattern 3 — Dual `async(Dispatchers.IO)` for parallel rating submission — Andrés Cárdenas:**

```kotlin
// app/src/main/java/com/example/goatly/ui/rating/RatingViewModel.kt
// Andrés — Sprint 4: Multi-threading
// async #1 — POST /applications/{id}/rate to backend (network)
// async #2 — dao.updateRating() to Room (local storage)
// Both run concurrently. UI updated only after both complete.

coroutineScope {
    val networkJob = async {
        val token = "Bearer ${TokenManager.getAccessToken()}"
        api.rateApplication(
            token = token,
            applicationId = applicationId,
            request = RateApplicationRequest(
                rating = rating,
                ratingFeedback = feedback,
                ratingPunctuality = punctuality,
                ratingQuality = quality,
                ratingAttitude = attitude
            )
        )
    }

    val localJob = async {
        dao.updateRating(
            applicationId = applicationId.toString(),
            rating = rating, feedback = feedback,
            punctuality = punctuality, quality = quality,
            attitude = attitude, status = "SYNCED"
        )
    }

    networkJob.await()
    localJob.await()
    // Total time = max(t_network, t_room) instead of t_network + t_room
}
```

**Threading model summary — Kotlin Sprint 4:**

| Pattern | Feature | Purpose | Implemented By |
|---|---|---|---|
| `async(Dispatchers.IO)` dual parallel | Analytics Dashboard | Parallel fetch apps + offers | Nicolás Torres |
| DataStore atomic writes | Savings goal persistence | Typed atomic preference updates | Nicolás Torres |
| `async(Dispatchers.IO)` dual parallel | PaymentDocumentsScreen | Parallel upload + Room write | Isabella Lozano |
| `combine()` + `distinctUntilChanged()` | HomeViewModel filter | Eliminates redundant applyFilters() calls | Isabella Lozano |
| `async(Dispatchers.IO)` dual parallel | Job Rating Submission | Parallel network POST + Room write | Andrés Cárdenas |
| `ConnectivityMonitor` NetworkCallback | EVC sync on reconnect | Auto-retry PENDING_UPLOAD ratings | Andrés Cárdenas |
| `derivedStateOf` in Compose | MyApplicationsScreen | Memoize apps/stats derivations | Andrés Cárdenas |

---

#### Caching Strategy — Kotlin

| Layer | Technology | Latency | Persistence | Applied To |
|---|---|---|---|---|
| 1 | In-memory singleton (TTL validation) | ~μs | Session only | PaymentInfoCache (10 min), OfferCache (5 min), ApplicationsViewModel cache |
| 2 | Room (SQLite) | ~ms | Across restarts | Applications, offers, payment info, analytics snapshots |
| 3 | FastAPI backend (HTTP) | ~s | Source of truth | Real-time fetch on cache miss |

**Cache invalidation on rating submission (Andrés Cárdenas):**

```kotlin
// app/src/main/java/com/example/goatly/ui/rating/RatingViewModel.kt
// Andrés — Sprint 4: Caching — invalidate ApplicationsCache after successful rating
// Forces MyApplicationsScreen to reload fresh data reflecting the new ratingStatus

// After networkJob.await() and localJob.await() both succeed:
_ratingSubmitted.tryEmit(Unit) // signals ApplicationsViewModel to refresh
```

The `_ratingSubmitted` SharedFlow is observed by `ApplicationsViewModel`, which calls `load()` to invalidate its in-memory cache and re-fetch from the backend on the next screen visit.

---

# New Sprint 4 Features — Detail

## Flutter — Staff App

### v. [S4] Application Status Distribution Dashboard — BQ16 (David Hernandez)

**Description:** A new analytics screen answering: *"What is the distribution of application statuses (pending, accepted, rejected) across all offers this semester?"*

**Backend endpoint:** `GET /analytics/status-distribution?semester=2026-10`

```python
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
    return [{"status": r.status, "count": r.count,
             "percentage": round(r.count / total * 100, 1) if total else 0}
            for r in results]
```

**Multi-threading:** Fetched in parallel with BQ11 and BQ15 via `Future.wait`.
**Eventual Connectivity:** Cache-first with yellow offline banner.
**Caching:** LRU (session) → Hive → `shared_preferences`.
**New view:** `ApplicationStatusDistributionScreen`

---

### w. [S4] Offer Lifecycle Analytics Screen — BQ15 (Santiago Reyes)

**Description:** A new analytics screen answering: *"What is the average number of days a job offer remains open before being closed or filled?"*

**Backend endpoint:** `GET /analytics/offer-lifecycle`

**Multi-threading:** `compute` (Dart isolate) for statistical computation; `Future.wait` for parallel fetch.
**Eventual Connectivity:** Cache-first — LRU → Hive → `shared_preferences` → empty state with retry.
**Caching:** Full 4-tier stack.
**New view:** `OfferLifecycleScreen`

---

### x. [S4] Staff Activity Leaderboard — BQ17 (Guillermo Hernández)

**Description:** A new analytics screen answering: *"Which staff members have the highest offer-creation rate in the last 30 days?"*

**Backend endpoint:** `GET /analytics/staff-activity?days=30`

**Multi-threading:** `Future.wait` in parallel with BQ15 and BQ16.
**Eventual Connectivity:** Cache-first with timestamp label.
**Caching:** LRU → Hive → `shared_preferences`.
**New view:** `StaffActivityLeaderboardScreen`

---

## Kotlin — Student App

### a. [S4] Occasional Job Analytics Dashboard — BQ18 (Nicolás Torres)

**Description:** A new financial analytics screen answering: *"What are my earnings broken down by category, and how am I progressing towards my savings goal?"*

**Multi-threading:** Dual `async(Dispatchers.IO)` — applications and offers fetched in parallel.
**Eventual Connectivity:** Cache-first with WifiOff banner. Room-persisted snapshots serve offline.
**Caching:** 5-minute TTL in-memory → Room → network fetch on miss.
**New view:** `OccasionalJobAnalyticsScreen`

---

### b. [S4] Job Calendar with Timeline & Conflict Detection (Nicolás Torres)

**Description:** A new calendar view answering: *"When are my scheduled job shifts, and are there any time conflicts?"*

**Multi-threading:** Parallel `async(Dispatchers.IO)` for applications and offers fetch.
**Eventual Connectivity:** Cache-first from Room. EVC banner displays "Sin conexión — datos guardados".
**Caching:** 5-minute TTL → Room → network fetch on miss.
**New view:** `JobCalendarScreen`

---

### c. [S4] Payment Documents Upload — Isabella Lozano

**Description:** A new screen allowing students to upload RUT, cédula, Daviplata account number, and phone number required to receive payment for accepted jobs.

**Multi-threading:** 2 `async(Dispatchers.IO)` in parallel — upload + Room write.
**Eventual Connectivity:** Pending upload flags in Room. Yellow WifiOff banner.
**Caching:** `PaymentInfoCache` singleton TTL 10 min. Fallback: RAM → Room → backend.
**New view:** `PaymentDocumentsScreen`

---

### d. [S4] Application History — BQ19 — Isabella Lozano

**Description:** A new screen answering: *"What is the history of my application statuses over time?"*

**Multi-threading:** Reuses `ApplicationsViewModel` async/await.
**Eventual Connectivity:** Served by `ApplicationsViewModel` offline fallback chain.
**Caching:** Reuses `ApplicationsViewModel` in-memory cache + Room.
**New view:** `ApplicationHistoryScreen`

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
// async #1 — network: POST /applications/{id}/rate
// async #2 — local: dao.updateRating() to Room with status="SYNCED"
// Both run concurrently. withContext(Dispatchers.Main) updates UI after both complete.
// Total time = max(t_network, t_room) instead of t_network + t_room

coroutineScope {
    val networkJob = async { api.rateApplication(token, applicationId, request) }
    val localJob   = async { dao.updateRating(..., status = "SYNCED") }
    networkJob.await()
    localJob.await()
}
```

**Eventual Connectivity:** If no network is available, rating is saved to Room with `ratingStatus = "PENDING_UPLOAD"`. Yellow offline banner displayed: *"Sin conexión. Tu calificación se guardará localmente y se sincronizará cuando vuelva la red."* `ConnectivityMonitor` (registered in `MainActivity.onCreate()`) automatically calls `syncPendingRatings()` when connectivity is restored, sending all pending ratings to the backend and updating their status to `"SYNCED"`. Logcat tag: `GOATLY_RATING`.

**Caching:** After a successful rating submission, `_ratingSubmitted.tryEmit(Unit)` signals `ApplicationsViewModel` to invalidate its in-memory cache and reload, ensuring `MyApplicationsScreen` reflects the updated `ratingStatus`. The BQ20 panel reads directly from Room via `ApplicationDao.getRatingBreakdown()` — no TTL needed as it always reflects the latest local state.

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
| BQ20 | Average performance rating breakdown by dimension | Sprint 4 | Andrés Cárdenas |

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
| `JobRatingScreen` | Andrés Cárdenas |

## Strategies Summary — Flutter Sprint 4

| Strategy | Implementation | Sprint introduced |
|---|---|---|
| **Eventual Connectivity** | `ConnectivityService` Stream + `pending_operations` FIFO queue + `SyncService` background flush | S2 → extended S4 |
| **Local Storage** | 5-tier: `flutter_secure_storage` → `sqflite` → `shared_preferences` → Hive → LRU (RAM) | S2 → extended S4 |
| **Multi-threading** | `async`/`await`, `Future.wait`, `compute` (Dart isolate), `Timer` debounce, fire-and-forget | S3 → extended S4 |
| **Caching** | 4-tier cache-first: LRU (~μs) → Hive (~ms) → `shared_preferences` (~ms) → FastAPI backend (~s) | S2 → extended S4 |

## Strategies Summary — Kotlin Sprint 4

| Strategy | Implementation | Sprint introduced |
|---|---|---|
| **Eventual Connectivity** | `ConnectivityMonitor` NetworkCallback + `ratingStatus = "PENDING_UPLOAD"` in Room + auto-sync on reconnect. Text data always saved locally. File uploads marked pending and retried on reconnect. | S2 → extended S4 |
| **Local Storage** | 3-tier: Room (`AppDatabase` v2 — applications with ratingStatus, GoatlyDatabase — offers, payment_info, analytics, calendar) + DataStore (savings goals, preferences) + SharedPreferences (JWT, pending queues). Migration MIGRATION_1_2 adds `ratingStatus` column. | S2 → extended S4 |
| **Multi-threading** | `async(Dispatchers.IO)` dual parallel for rating submission (network + Room), analytics (apps + offers), and payment documents (upload + Room write). `combine()` + `distinctUntilChanged()` for filter recomputation. `derivedStateOf` for Compose memoization. | S2 → extended S4 |
| **Caching** | 3-tier: in-memory TTL singletons (PaymentInfoCache 10 min, OfferCache 5 min) → Room (cross-session) → FastAPI backend. Cache invalidated via `_ratingSubmitted` SharedFlow after successful rating. | S2 → extended S4 |

## Ethics Video

Link: https://www.youtube.com/watch?v=GCJj2DmBCAM
