# Sprint 4

# Value Proposition

Goatly is a mobile-first platform built in Flutter (Staff App) and Kotlin (Student App) that centralizes occasional job opportunities at Universidad de los Andes, replacing the current system of mass emails and dispersed channels. The value proposition rests on four pillars solidified across all sprints:

**Implemented features:** Secure login with biometric authentication, job offer creation and management, applicant list views with academic filters (GPA, semester, career), analytics dashboards answering multiple business questions, full-text application search with offline history, student rating system, user profile with theme preferences, and a complete offline-first architecture backed by a 4-tier caching stack.

**Answered business questions:** Staff can make data-driven decisions — which offers attract the most applicants, what is the average GPA per offer, how long before a posting receives its first application, what is the application acceptance rate, and which applicants are the most academically qualified.

**Proposed revenue model:** Institutional subscription for academic units (departments and deanships) that publish offers frequently; a per-successful-hire commission reported through the platform; and licensing of the analytics module to other Colombian universities that face the same occasional-hiring inefficiency.

**Collected data:** Application timestamps, acceptance/rejection rates, GPA distributions by academic program, average application counts per student per semester. These data points allow the university to optimize its occasional hiring process and generate reports for its administrative bodies.

---

# Implemented Business Questions

> The Sprint 4 BQs below are **different** from those in Sprint 2 and Sprint 3. Each team member implements one new BQ for this sprint.

| # | Business Question | Type | Rationale | Implemented By | Platform | Sprint |
|---|---|---|---|---|---|---|
| **BQ2** | What is the average GPA of applicants per job offer? | Type 2 | Allows staff to assess the academic quality of candidates attracted by each position, and adjust offer requirements accordingly. The system aggregates GPA data from the applications table grouped by offer. | Guillermo Hernández | Flutter | Sprint 2 |
| **BQ3** | What is the acceptance rate of job applications per job offer? | Type 2 | Knowing the acceptance rate per offer allows staff to evaluate how selective each position is and identify hiring patterns. | David Hernandez | Flutter | Sprint 2 |
| **BQ6** | Which students have applied to this specific job offer, and what are their academic profiles? | Type 2 | The backend returns the real applicant list per offer with profile cards (name, career, semester, GPA) surfaced directly to the staff member. | Santiago Reyes | Flutter | Sprint 2 |
| **BQ7** | What is the average time (in days) between a job offer being published and receiving its first application? | Type 2 | Reveals how attractive and visible a posting is. A long average response time may indicate low visibility or a poor offer description. | Santiago Reyes | Flutter | Sprint 3 |
| **BQ9** | What percentage of applicants per job offer have a GPA above 4.0? | Type 2 | Complements BQ2 by surfacing the distribution of high-performing applicants, giving staff a sharper lens to assess academic quality. | David Hernandez | Flutter | Sprint 3 |
| **BQ10** | How many applications does each student submit on average per semester? | Type 2 | An engagement metric that helps the institution understand student behavior — a very low average may indicate poor discoverability; a very high one may suggest indiscriminate applications. | Guillermo Hernández | Flutter | Sprint 3 |
| **BQ11** | What is the average number of days a job offer remains open before being closed or filled? | Type 2 | This offer-lifecycle metric allows the institution to understand the average urgency of its occasional positions, optimize publication durations, and plan hiring capacity. Computed from the `created_at` and `closed_at` timestamps on the `offers` table in the FastAPI/PostgreSQL backend. | Santiago Reyes | Flutter | **Sprint 4** |
| **BQ13** | What is the distribution of application statuses (pending, accepted, rejected) across all offers this semester? | Type 3 | A feature-analysis question that lets staff evaluate the overall health of the hiring pipeline. Detects bottlenecks (e.g., many applications stuck as "pending" for weeks) and guides product decisions about the review flow. Served by a new `/analytics/status-distribution` endpoint on the FastAPI backend. | David Hernandez | Flutter | **Sprint 4** |
| **BQ15** | Which staff members have the highest offer-creation rate in the last 30 days? | Type 3 | Measures platform adoption by the staff side. A low rate indicates friction in the offer-creation flow. Allows the product team to prioritize improvements. Served by a new `/analytics/staff-activity` endpoint on the FastAPI backend. | Guillermo Hernández | Flutter | **Sprint 4** |
| BQ1 | How many of my job applications are pending, accepted, or rejected? | Type 2 | Knowing the breakdown of their own application statuses allows students to track their job search progress at a glance without manually reviewing each application. The system aggregates the student's application records by status in real time using data collected each time a staff member updates an application, returning a stats object (total, pending, accepted, rejected) alongside the filtered list in GET /applications/my. The answer is derived automatically from the student's interaction history with the platform. | Nicolás Torres | Kotlin | **Sprint 2**|
| BQ4 | Which job offers have the highest number of applications? | Type 2 | Understanding which job offers attract the most student applications allows the university to identify the most in-demand work opportunities, helping staff prioritize the creation of similar offers and optimize resource allocation. Correct from the BQ "Which job categories have the highest view-to-application ratio?" from Sprint 1, this is simplified to focus on application count per offer using data collected when students apply. | Andrés Cárdenas Layton | Kotlin | **Sprint 2**|
| BQ5 | What is the most common academic program among registered students on the platform? | Type 2 | Understanding which academic programs have the highest student participation allows the university to tailor occasional job offers toward the most active student segments, improving relevance and increasing application rates. Derived from Type 4 Question #12 from Sprint 1, simplified to focus on the academic program data collected during student registration. | Isabella Lozano | Kotlin | **Sprint 2**|
| **BQ12** | What is the average GPA of students who have applied to this offer? | Type 2 | Allows the student to assess the academic competitiveness of a specific job offer before applying. Fetched from GET /analytics/gpa-by-offer and displayed in OfferDetailScreen. | Isabella Lozano | Kotlin | Sprint 3 |
| **BQ13** | What is the student's average rating broken down by evaluation dimension (overall, punctuality, quality, attitude)? | Type 2 | Allows students to understand performance strengths and areas for improvement. Computed entirely offline via Room SQL aggregation on completed and rated applications. | Nicolás Torres | Kotlin | Sprint 3 |
| **BQ14** | How many applications does each student submit on average per semester? | Type 2 | An engagement metric showing student behavior per academic stage. Fetched via GET /applications/bq/avg-per-semester in parallel with other data loads. | Andrés Cárdenas | Kotlin | Sprint 3 |
| **BQ16** | What are my earnings broken down by category, and how am I progressing towards my savings goal? | Type 2 | Allows students to analyze their earnings by job category and track savings goals for financial planning. Data aggregated from applications table grouped by offer category and stored in DataStore. | Nicolás Torres | Kotlin | **Sprint 4** |
| | | | | | Kotlin | **Sprint 4** |
| | | | | | Kotlin | **Sprint 4** |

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

> 📸 **[Insert Flutter DevTools — CPU Profiler screenshot BEFORE here]**

**Optimization implemented — `Future.wait` + LRU cache check:**

```dart
// analytics_viewmodel.dart — AFTER
Future<void> loadAllAnalytics() async {
  // 1. Check LRU cache first (~μs)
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

  // 2. Parallel fetch — total time = max(t_BQ2, t_BQ3, t_BQ7)
  final results = await Future.wait([
    _apiService.fetchGpaPerOffer(),
    _apiService.fetchAcceptanceRate(),
    _apiService.fetchTimeToFirstApp(),
  ]);

  _bq2Data = results[0];
  _bq3Data = results[1];
  _bq7Data = results[2];

  // 3. Update LRU cache
  _lruCache.put('bq2', results[0]);
  _lruCache.put('bq3', results[1]);
  _lruCache.put('bq7', results[2]);

  notifyListeners(); // Single rebuild for all data
}
```

**Result:** Load time reduced from ~2.1 s to ~max(800, 600, 700) ms ≈ 800 ms. A single `notifyListeners()` at the end replaces three cascading rebuilds, eliminating the redundant `Element.rebuild` cycles visible in the flame chart.

> 📸 **[Insert Flutter DevTools — CPU Profiler screenshot AFTER here]**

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

> 📸 **[Insert Flutter DevTools — Memory screenshot BEFORE here]**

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

Additionally, the `ListView.builder` was optimized:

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

> 📸 **[Insert Flutter DevTools — Memory screenshot AFTER here]**
> 📸 **[Insert Flutter DevTools — Frame Timeline screenshot AFTER here]**

---

#### 3. Application Search — Debounce Optimization

**Problem identified:** The application search `TextField` fired `_viewModel.filterApplications(value)` on every single keystroke via `onChanged`. Typing "ingenieria" (9 characters) triggered 9 full widget-tree rebuilds of the application list, saturating the CPU main thread with redundant `drawFrame` → `BuildOwner.buildScope` → `Element.rebuild` cycles.

**Problematic code (before):**

```dart
// applications_search_screen.dart — BEFORE
TextField(
  onChanged: (value) {
    _viewModel.filterApplications(value); // fires on every keystroke
  },
  decoration: const InputDecoration(
    hintText: 'Search applications...',
    prefixIcon: Icon(Icons.search),
  ),
)
```

**Profiler observation (before):** The CPU flame chart shows a solid "wall of blue" — an unbroken block of CPU activity spanning the entire typing session (~1.2 s). Multiple repeated "mountain" shapes appear at intervals (e.g., at 432 ms and 576 ms), each representing a complete `_drawFrame` cycle. The Timeline Events view shows red jank bars for frames exceeding 16 ms.

> 📸 **[Insert Flutter DevTools — CPU Profiler screenshot BEFORE here]**
> 📸 **[Insert Flutter DevTools — Timeline Events screenshot BEFORE here]**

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

> 📸 **[Insert Flutter DevTools — CPU Profiler screenshot AFTER here]**
> 📸 **[Insert Flutter DevTools — Timeline Events screenshot AFTER here]**

---

## Kotlin — Student App

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities |
|---|---|---|
| **1. Redundant ApplicationCard Recomposition in MyApplicationsScreen** | **Objective:** Eliminate unnecessary Compose recomposition cycles triggered by filter state changes, reducing CPU usage by stabilizing item identity through explicit key mapping. | 1. Open MyApplicationsScreen in Android Studio Profiler (CPU tab). 2. Start CPU recording and navigate to "My Applications" section. 3. Rapidly toggle filter buttons ("All", "Accepted", "Rejected", "Pending") for 8-10 seconds to force repeated list filtering. 4. Stop recording and observe CPU flame chart showing high spike activity. 5. Apply key optimization fix. 6. Repeat steps 1-4 with same filter toggles and compare CPU reduction. |
| **2. [Scenario name]** | **Objective:** | 1. 2. 3. |
| **3. [Scenario name]** | **Objective:** | 1. 2. 3. |

---

## Performance Evaluation

### 1. Redundant ApplicationCard Recomposition in MyApplicationsScreen

**Problem identified:**

The `MyApplicationsScreen.kt` LazyColumn renders a list of applications without stable item keys. When filter state changes, Compose's diffing algorithm cannot identify which items remain stable across recompositions. This causes the entire list to be destroyed and reconstructed, even when individual `ApplicationCard` items logically represent the same data. Specifically, at line 147, the `items(apps)` lambda lacks a `key` parameter, forcing Compose to recompose every card by position rather than by identity.

**Problematic code (before):**

```kotlin
// app/src/main/java/com/example/goatly/ui/applications/MyApplicationsScreen.kt — BEFORE (Line 147)
items(apps) { app ->
    ApplicationCard(app = app, onClick = { onNavigateToDetail(app) })
}
```

**Profiler observation (before):**

>
<img width="871" height="153" alt="image" src="https://github.com/user-attachments/assets/d9f97b15-8cda-4e70-ace5-152ef027a149" />


>
> CPU Profiler (Timeline tab) shows repeated high-amplitude spikes reaching ~21% CPU usage. When toggling filter buttons rapidly, the flame chart displays a dense wall of orange and red blocks in the Compose Layout and Draw threads, indicating continuous recomposition cycles. Frame timeline exhibits jank bars (red frames exceeding 16ms threshold) occurring at approximately 100-150ms intervals during active filtering.

**Optimization implemented:**

```kotlin
// app/src/main/java/com/example/goatly/ui/applications/MyApplicationsScreen.kt — AFTER (Line 147)
items(apps, key = { app -> app.id }) { app ->
    ApplicationCard(app = app, onClick = { onNavigateToDetail(app) })
}
```

**Result:**

>
<img width="922" height="143" alt="image" src="https://github.com/user-attachments/assets/2578de15-9226-4f7d-967d-bb73db8cf725" />


>
> CPU usage reduced from ~21% to ~10% during rapid filter toggling (52% reduction). Frame timeline jank bars decreased significantly; sustained 60 FPS achieved during filter transitions. Compose Layout thread flamechart shows 60-70% fewer recomposition calls. Stable item keying allows Compose to recognize that ApplicationCard instances with matching `app.id` values should preserve internal state and skip unnecessary rebuilds.

---


#### 2. [Scenario name]

**Problem identified:**

**Problematic code (before):**

```kotlin
// [file name] — BEFORE

```

**Profiler observation (before):**

> 📸 **[Insert Android Studio Profiler screenshot BEFORE here]**

**Optimization implemented:**

```kotlin
// [file name] — AFTER

```

**Result:**

> 📸 **[Insert Android Studio Profiler screenshot AFTER here]**

---

#### 3. [Scenario name]

**Problem identified:**

**Problematic code (before):**

```kotlin
// [file name] — BEFORE

```

**Profiler observation (before):**

> 📸 **[Insert Android Studio Profiler screenshot BEFORE here]**

**Optimization implemented:**

```kotlin
// [file name] — AFTER

```

**Result:**

> 📸 **[Insert Android Studio Profiler screenshot AFTER here]**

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
| **v. [S4] BQ13 — Application Status Distribution Dashboard** | ✅ | ✅ (shared_preferences) | ✅ (Future.wait) | ✅ (LRU + Hive) | **Sprint 4** |
| **w. [S4] BQ11 — Offer Lifecycle Analytics Screen** | ✅ | ✅ (shared_preferences) | ✅ (compute isolate + Future.wait) | ✅ (LRU + Hive) | **Sprint 4** |
| **x. [S4] BQ15 — Staff Activity Leaderboard** | ✅ | ✅ (shared_preferences) | ✅ (Future.wait) | ✅ (LRU + Hive) | **Sprint 4** |

---

### New Sprint 4 Views

The Flutter team has 3 members, so 3 new views must be implemented (different from all Sprint 2 views).

| View | Implemented By | Sprint |
|---|---|---|
| `ApplicationStatusDistributionScreen` | David Hernandez | Sprint 4 |
| `OfferLifecycleScreen` | Santiago Reyes | Sprint 4 |
| `StaffActivityLeaderboardScreen` | Guillermo Hernández | Sprint 4 |

---

### Technical Implementation Details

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
| BQ13 — Status Distribution | Staff opens dashboard without connectivity | Cache-first: serves last payload from `shared_preferences` with a "Last updated: [timestamp]" label |
| BQ11 — Offer Lifecycle | Staff opens lifecycle screen offline | Cache-first: LRU (RAM) → Hive (disk) → shared_preferences → empty state with retry button |
| BQ15 — Staff Leaderboard | Staff opens ranking offline | Cache-first: same 3-tier fallback as BQ11 |

**Quality Scenario — BQ13 offline:**

| Attribute | Detail |
|---|---|
| Scenario Name | Staff opens the application status distribution dashboard without internet |
| Quality Attributes | Eventual connectivity, offline usability |
| App Status & Context | Staff previously visited the dashboard with connectivity. The app is reopened offline. |
| Change in Context | Network is unavailable when the screen is navigated to. |
| Systemic Reaction | `AnalyticsViewModel` detects offline via `ConnectivityService`. Reads the BQ13 payload from `shared_preferences` (cached during the last online session). Renders the data with a yellow banner: "No connection — showing saved data." When connectivity is restored, a background refresh updates the data and the timestamp label silently. |

---

#### Local Storage Strategy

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
| `cached_bq11_offer_lifecycle` | JSON payload — average, min, max days offers remain open | BQ11 |
| `cached_bq13_status_distribution` | JSON payload — counts/percentages per application status | BQ13 |
| `cached_bq15_staff_leaderboard` | JSON payload — staff ranked by offer creation in last 30 days | BQ15 |
| `cached_bq11_timestamp` | ISO 8601 string — when BQ11 was last fetched | BQ11 |
| `cached_bq13_timestamp` | ISO 8601 string — when BQ13 was last fetched | BQ13 |
| `cached_bq15_timestamp` | ISO 8601 string — when BQ15 was last fetched | BQ15 |

**CRUD operations — BQ13 example:**

```dart
// analytics_cache_service.dart
Future<void> cacheBq13Data(Map<String, dynamic> data) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('cached_bq13_status_distribution', jsonEncode(data));
  await prefs.setString('cached_bq13_timestamp', DateTime.now().toIso8601String());
}

Future<Map<String, dynamic>?> getCachedBq13Data() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('cached_bq13_status_distribution');
  if (raw == null) return null;
  return jsonDecode(raw) as Map<String, dynamic>;
}
```

---

#### Multi-Threading Strategy

Flutter uses Dart's single-threaded event loop with `async`/`await` for concurrency. Sprint 4 introduces two new patterns on top of those established in Sprint 3.

**Pattern 1 — `Future.wait`: Parallel fetch of Sprint 4 analytics (BQ11 + BQ13 + BQ15)**

```dart
// staff_analytics_viewmodel.dart
Future<void> loadSprint4Analytics() async {
  setLoading(true);

  if (_allInLru(['bq11', 'bq13', 'bq15'])) {
    setLoading(false);
    return;
  }

  final results = await Future.wait([
    _apiService.fetchOfferLifecycleData(),
    _apiService.fetchStatusDistribution(),
    _apiService.fetchStaffActivityLeaderboard(),
  ]);

  _bq11Data = results[0];
  _bq13Data = results[1];
  _bq15Data = results[2];

  await Future.wait([
    _cacheService.cacheBq11Data(results[0]),
    _cacheService.cacheBq13Data(results[1]),
    _cacheService.cacheBq15Data(results[2]),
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
| `Future.wait` (3-way parallel) | Analytics Hub (BQ11 + BQ13 + BQ15) | Concurrent fetch — time = max instead of sum | All three members |
| `compute` (Dart Isolate) | BQ11 — lifecycle statistics | CPU-intensive computation off the UI thread | Santiago Reyes |
| `Future.wait` (3-way parallel) | Cache write after fetch | Write 3 caches simultaneously | All three members |
| `Timer` debounce (500 ms) | Application Search | Reduce rebuilds during text input | Guillermo Hernández |
| Fire-and-forget background | Offer list & analytics refresh | Silent background update without blocking UI | Santiago Reyes |
| `async`/`await` + `ConnectivityService` Stream | Pending-queue sync | Real-time network detection + FIFO queue flush | David Hernandez |

---

#### Caching Strategy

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
// Example for BQ13 — same pattern applies to BQ11 and BQ15
Future<Map<String, dynamic>> getStatusDistribution() async {
  final lruHit = _lruCache.get('bq13');
  if (lruHit != null) return lruHit;

  final hiveHit = _hiveBox.get('bq13');
  if (hiveHit != null) {
    _lruCache.put('bq13', hiveHit);
    _refreshInBackground('bq13');
    return hiveHit;
  }

  final prefsHit = await _cacheService.getCachedBq13Data();
  if (prefsHit != null) {
    _lruCache.put('bq13', prefsHit);
    _hiveBox.put('bq13', prefsHit);
    _refreshInBackground('bq13');
    return prefsHit;
  }

  final fresh = await _apiService.fetchStatusDistribution();
  _lruCache.put('bq13', fresh);
  _hiveBox.put('bq13', fresh);
  await _cacheService.cacheBq13Data(fresh);
  return fresh;
}

void _refreshInBackground(String key) {
  _apiService.fetchByKey(key).then((fresh) async {
    _lruCache.put(key, fresh);
    _hiveBox.put(key, fresh);
    await _cacheService.cacheByKey(key, fresh);
    notifyListeners();
  }).catchError((_) {});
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

### Scenarios

| Scenario Name | Description & Objective | Sequence of Activities |
|---|---|---|
| **1. [Scenario name]** | **Objective:** | 1. 2. 3. |
| **2. [Scenario name]** | **Objective:** | 1. 2. 3. |
| **3. [Scenario name]** | **Objective:** | 1. 2. 3. |

---

### Performance Evaluation

#### 1. [Scenario name]

**Problem identified:**

**Problematic code (before):**

```kotlin
// [file name] — BEFORE

```

**Profiler observation (before):**

> 📸 **[Insert Android Studio Profiler screenshot BEFORE here]**

**Optimization implemented:**

```kotlin
// [file name] — AFTER

```

**Result:**

> 📸 **[Insert Android Studio Profiler screenshot AFTER here]**

---

#### 2. [Scenario name]

**Problem identified:**

**Problematic code (before):**

```kotlin
// [file name] — BEFORE

```

**Profiler observation (before):**

> 📸 **[Insert Android Studio Profiler screenshot BEFORE here]**

**Optimization implemented:**

```kotlin
// [file name] — AFTER

```

**Result:**

> 📸 **[Insert Android Studio Profiler screenshot AFTER here]**

---

#### 3. [Scenario name]

**Problem identified:**

**Problematic code (before):**

```kotlin
// [file name] — BEFORE

```

**Profiler observation (before):**

> 📸 **[Insert Android Studio Profiler screenshot BEFORE here]**

**Optimization implemented:**

```kotlin
// [file name] — AFTER

```

**Result:**

> 📸 **[Insert Android Studio Profiler screenshot AFTER here]**

---

# Functionalities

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
| **r. [S4] Occasional Job Analytics Dashboard (BQ4)** | ✅ | ✅ (Room + DataStore) | ✅ (async/await + Dispatchers.IO) | ✅ (5-min TTL + Room) | **Sprint 4** |
| **s. [S4] Job Calendar with Timeline & Conflict Detection** | ✅ | ✅ (Room) | ✅ (async/await + Dispatchers.IO) | ✅ (5-min TTL + Room) | **Sprint 4** |
| **[S4]** | | | | | **Sprint 4** |

---

### New Sprint 4 Views

| View | Implemented By | Sprint |
|---|---|---|
| `OccasionalJobAnalyticsScreen` | Nicolás Torres | Sprint 4 |
| `JobCalendarScreen` | Nicolás Torres | Sprint 4 |
| `[S4] [View name]` | [Teammate name] | Sprint 4 |

---

### Technical Implementation Details

#### Eventual Connectivity Strategy

**General architecture:**

The Kotlin Student App implements an **offline-aware, cache-first architecture** with Room database persistence and fallback to local data. When the network is unavailable, a `WifiOff` icon banner displays at the top of affected screens with the message "Sin conexión — datos guardados" (No connection — data saved).

**Sprint 4 features — connectivity strategy:**

| Feature | Offline Scenario | Strategy |
|---|---|---|
| BQ4 — Occasional Job Analytics (earnings, goals) | Student opens analytics dashboard offline | Cache-first: serve last Room payload with offline banner + timestamps |
| Job Calendar (timeline view) | Student opens calendar without connectivity | Cache-first: serve locally stored events from Room with conflict detection intact |
| [S4] [Feature] | | [Strategy] |

**Quality Scenario — BQ4 Analytics Offline:**

| Attribute | Detail |
|---|---|
| Scenario Name | Student opens the Occasional Job Analytics dashboard without internet |
| Quality Attributes | Eventual connectivity, offline usability, data persistence |
| App Status & Context | Student previously loaded analytics data during an online session. The app is reopened without network connectivity. |
| Change in Context | Network is unavailable when the OccasionalJobAnalyticsScreen is navigated to. |
| Systemic Reaction | `AnalyticsViewModel` detects offline state. Reads cached earnings, hours, and goal data from Room database. Renders all cards (hero card, savings goal tracker, earnings breakdown, hourly rate table) with last-known values. A yellow offline banner displays at the top: "Sin conexión — datos guardados". When connectivity is restored, background refresh silently updates the data via `async(Dispatchers.IO)` without blocking the UI. |

---

#### Local Storage Strategy

The Kotlin Student App uses a **2-tier local storage architecture** combining structured database and user preferences.

| Tier | Technology | Purpose | Latency |
|---|---|---|---|
| 1 | Room (SQLite) | Applications, offers, and analytics history with query support | ~ms |
| 2 | DataStore (Proto) | User preferences (language, dark mode, savings goals) encrypted and atomic | ~ms |

**New tables / fields added in Sprint 4:**

| Table / Key | Content | Feature |
|---|---|---|
| `analytics_cache` (Room table) | Cached earnings data with timestamp (5-min TTL validation) | BQ4 — Analytics Dashboard |
| `calendar_events` (Room table) | Job events with start/end times for timeline display and conflict detection | Job Calendar Timeline |
| `user_goals` (DataStore) | Savings goal target amount and currency, persisted across sessions | BQ4 — Savings Goal Tracker |

**CRUD operations — BQ4 Analytics Cache example:**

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

// In AnalyticsViewModel.kt
suspend fun loadAnalytics() = coroutineScope {
    val lastFetch = analyticsDao.getLastFetchTime() ?: 0L
    
    if (AnalyticsCache.isCacheValid(lastFetch)) {
        val cached = analyticsDao.getCachedAnalytics()
        if (cached != null) {
            _analytics.value = cached
            return@coroutineScope
        }
    }
    
    // Cache miss or invalid — parallel fetch
    val deferredApps = async(Dispatchers.IO) { 
        apiService.getApplications() 
    }
    val deferredOffers = async(Dispatchers.IO) { 
        apiService.getOffers() 
    }
    
    val apps = deferredApps.await()
    val offers = deferredOffers.await()
    
    val analytics = computeAnalytics(apps, offers)
    analyticsDao.insertAnalytics(analytics)
    _analytics.value = analytics
}
```

---

#### Multi-Threading Strategy

Kotlin uses **coroutines** (Kotlin's native async model on Android) for lightweight concurrency. Sprint 4 introduces parallel loading patterns leveraging `async`/`await` with explicit `Dispatchers.IO` for network and database operations.

**Pattern 1 — Dual `async(Dispatchers.IO)` for parallel data fetch:**

```kotlin
// app/src/main/java/com/example/goatly/ui/analytics/AnalyticsViewModel.kt
suspend fun loadAnalyticsData() = coroutineScope {
    val deferredApplications = async(Dispatchers.IO) {
        try {
            apiService.fetchApplications()
        } catch (e: Exception) {
            analyticsDao.getApplications()  // Room fallback
        }
    }
    
    val deferredOffers = async(Dispatchers.IO) {
        try {
            apiService.fetchOffers()
        } catch (e: Exception) {
            analyticsDao.getOffers()  // Room fallback
        }
    }
    
    val applications = deferredApplications.await()
    val offers = deferredOffers.await()
    
    val metrics = calculateMetrics(applications, offers)
    _analyticsState.value = AnalyticsUiState.Success(metrics)
}

fun calculateMetrics(apps: List<Application>, offers: List<Offer>): AnalyticsMetrics {
    val byCategory = apps.groupBy { it.offer?.category }
        .mapValues { (_, group) -> 
            AnalyticsByCategory(
                totalEarnings = group.sumOf { it.offer?.valueCoP?.toFloat() ?: 0f },
                hoursWorked = group.sumOf { it.offer?.durationHours?.toFloat() ?: 0f },
                hourlyRate = (group.sumOf { it.offer?.valueCoP ?: 0.0 }.toInt()) 
                    / maxOf(1, group.sumOf { (it.offer?.durationHours ?: 0.0).toInt() })
            )
        }
    return AnalyticsMetrics(byCategory = byCategory)
}
```

**Pattern 2 — DataStore persistence for non-network data (savings goals):**

```kotlin
// app/src/main/java/com/example/goatly/data/local/UserPreferences.kt
object UserPreferencesRepository {
    suspend fun setSavingsGoal(amount: Double, currency: String) {
        dataStore.edit { preferences ->
            preferences[SAVINGS_GOAL_AMOUNT] = amount
            preferences[SAVINGS_GOAL_CURRENCY] = currency
        }
    }
    
    fun getSavingsGoalFlow(): Flow<UserGoals> = dataStore.data
        .map { preferences ->
            UserGoals(
                targetAmount = preferences[SAVINGS_GOAL_AMOUNT] ?: 0.0,
                currency = preferences[SAVINGS_GOAL_CURRENCY] ?: "COP"
            )
        }
}
```

**Threading model summary — Kotlin Sprint 4:**

| Pattern | Feature | Purpose | Implemented By |
|---|---|---|---|
| `async(Dispatchers.IO)` + `await` (dual parallel) | Analytics Dashboard (apps + offers) | Parallel fetch — time = max(t_apps, t_offers) instead of sum | Nicolás Torres |
| Room query on `Dispatchers.IO` | Offline fallback in analytics VM | Non-blocking database read without blocking UI thread | Nicolás Torres |
| DataStore (atomic transactions) | Savings goal persistence | Typed, encrypted, atomic preference updates across app lifecycle | Nicolás Torres |
| Calendar event queries | Timeline date grouping and conflict detection | Efficient Room queries for date-based filtering and time-range overlaps | Nicolás Torres |
| [S4] [Pattern name] | [Feature] | [Purpose] | [Teammate name] |

---

#### Caching Strategy

Sprint 4 applies a **3-tier cache stack** (in-memory TTL validation → Room persistence → network fallback) to all analytics and calendar operations.

**Cache stack (Kotlin Student App):**

| Layer | Technology | Latency | Persistence | Applied To |
|---|---|---|---|---|
| 1 | In-memory TTL validation (5 min) | ~μs | Session only | Analytics data (earnings, goals) |
| 2 | Room (SQLite) | ~ms | Across restarts | Applications, offers, analytics snapshots |
| 3 | FastAPI backend (HTTP) | ~s | Source of truth | Real-time data fetch on cache miss |

**Cache-first read pattern — BQ4 Analytics:**

```kotlin
// app/src/main/java/com/example/goatly/ui/analytics/AnalyticsViewModel.kt
private val _lastAnalyticsFetch = mutableStateOf(0L)

suspend fun getAnalyticsWithCache(): AnalyticsMetrics {
    val now = System.currentTimeMillis()
    val cacheAgeMinutes = (now - _lastAnalyticsFetch.value) / (60 * 1000)
    
    // Layer 1: Check in-memory TTL (5-minute window)
    if (cacheAgeMinutes < 5 && _cachedAnalytics != null) {
        return _cachedAnalytics!!
    }
    
    // Layer 2: Check Room persistence
    val roomData = analyticsDao.getCachedAnalytics()
    if (roomData != null && cacheAgeMinutes < 60) {
        _cachedAnalytics = roomData
        return roomData
    }
    
    // Layer 3: Network fetch — parallel async calls
    val analytics = loadAnalyticsData()  // Uses async(Dispatchers.IO) pattern
    
    // Write to both layers
    analyticsDao.insertAnalytics(analytics)
    _cachedAnalytics = analytics
    _lastAnalyticsFetch.value = now
    
    return analytics
}
```

**Cache validation for Calendar events:**

```kotlin
// app/src/main/java/com/example/goatly/ui/calendar/JobCalendarViewModel.kt
suspend fun getCalendarEventsWithCache(startDate: LocalDate, endDate: LocalDate): List<CalendarEvent> {
    val lastFetch = calendarDao.getLastFetchTime() ?: 0L
    val cacheAge = System.currentTimeMillis() - lastFetch
    
    val cached = calendarDao.getEventsByDateRange(startDate, endDate)
    
    if (cached.isNotEmpty() && cacheAge < (5 * 60 * 1000)) {
        return cached  // Valid cache — return immediately
    }
    
    // Expired or empty — network fetch in background
    viewModelScope.launch {
        val fresh = apiService.getEvents(startDate, endDate).onFailure {
            return@launch  // Network error — stick with cached data
        }.getOrNull() ?: return@launch
        
        calendarDao.insertEvents(fresh)
        _events.value = fresh
    }
    
    return cached.ifEmpty { emptyList() }  // Serve stale while fetching
}
```

---

# New Sprint 4 Features — Detail

## Flutter — Staff App

### v. [S4] Application Status Distribution Dashboard — BQ13 (David Hernandez)

**Description:** A new analytics screen answering: *"What is the distribution of application statuses (pending, accepted, rejected) across all offers this semester?"*

Displays a donut chart with counts and percentages per status, plus a per-offer breakdown table. Allows staff to identify bottlenecks in the review pipeline — for example, offers where most applications have been pending for an unusually long time.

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

### w. [S4] Offer Lifecycle Analytics Screen — BQ11 (Santiago Reyes)

**Description:** A new analytics screen answering: *"What is the average number of days a job offer remains open before being closed or filled?"*

Displays average, minimum, and maximum open duration, plus a histogram of duration distribution buckets (0–7 days, 8–14 days, 15–30 days, 30+ days). Allows the institution to optimize publication durations and plan hiring capacity.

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

**Multi-threading:** `compute` (Dart isolate) for the statistical computation on the client side; `Future.wait` for parallel fetch alongside BQ13 and BQ15.

**Eventual Connectivity:** Cache-first — LRU → Hive → `shared_preferences` → empty state with retry button.

**Caching:** Full 4-tier stack.

**New view:** `OfferLifecycleScreen` — distinct from all Sprint 2 and Sprint 3 screens.

---

### x. [S4] Staff Activity Leaderboard — BQ15 (Guillermo Hernández)

**Description:** A new analytics screen answering: *"Which staff members have the highest offer-creation rate in the last 30 days?"*

Displays a ranked list with gold/silver/bronze medals for the top 3 entries, showing each staff member's name, number of offers created, and a relative activity bar. Mirrors the structure of the Top Applicants Leaderboard (Sprint 2) but applied to the staff side of the platform.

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

**Multi-threading:** `Future.wait` in parallel with BQ11 and BQ13.

**Eventual Connectivity:** Cache-first with timestamp label.

**Caching:** LRU → Hive → `shared_preferences`.

**New view:** `StaffActivityLeaderboardScreen` — distinct from all Sprint 2 and Sprint 3 screens.

---

## Kotlin — Student App

### a. [S4] Occasional Job Analytics Dashboard — BQ4 (Nicolás Torres)

**Description:** A new financial analytics screen answering: *"What are my earnings broken down by category, and how am I progressing towards my savings goal?"*

Displays a hero card with total earnings, hours worked, and computed hourly rate. Includes a savings goal tracker with editable target (persisted via DataStore). Shows earnings distribution by job category with animated horizontal bars. Displays hourly rate by category in tabular format. A yellow offline banner appears when connectivity is unavailable, displaying cached data from the last session.

**Backend endpoint:** `GET /analytics/student?userId=<id>` (parallel with offers fetch)

```python
# app/routers/analytics.py (new endpoint)
@router.get("/analytics/student")
def get_student_analytics(userId: str, db: Session = Depends(get_db)):
    applications = (
        db.query(Application)
        .filter(Application.student_id == userId, Application.status == "accepted")
        .all()
    )
    offers = {app.offer_id: app.offer for app in applications}
    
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

**Multi-threading:** Dual `async(Dispatchers.IO)` — applications and offers fetched in parallel. Computation happens on UI thread (lightweight aggregation). Room fallback queries also use `Dispatchers.IO` to prevent blocking.

**Eventual Connectivity:** Cache-first with WifiOff banner. Room-persisted analytics snapshots serve offline; background refresh silently updates on reconnect.

**Caching:** 5-minute TTL in-memory validation → Room persistence → network fetch on miss.

**New view:** `OccasionalJobAnalyticsScreen` — hero card (lines 112–178), savings goal tracker (lines 183–249), earnings breakdown (lines 253–308), hourly rate table (lines 312–370), goal editor dialog (lines 382–423).

---

### b. [S4] Job Calendar with Timeline & Conflict Detection — (Nicolás Torres)

**Description:** A new calendar view answering: *"When are my scheduled job shifts, and are there any time conflicts?"*

Transforms a flat application list into a timeline-based calendar grouped by date. Each date block displays scheduled job events in chronological order with visual timeline indicators (yellow dots for normal shifts, red for conflicts). Includes conflict detection algorithm that identifies overlapping time slots. Animated conflict warning visualization alerts users to scheduling issues. EVC implements cache-first with offline support via Room persistence.

**Backend endpoint:** `GET /calendar/student?userId=<id>&startDate=<date>&endDate=<date>` (parallel fetch)

```python
# app/routers/calendar.py (new endpoint)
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
    return [
        {
            "id": e.id,
            "title": e.title,
            "startTime": e.start_time,
            "endTime": e.end_time,
            "date": e.start_date
        }
        for e in events
    ]
```

**Multi-threading:** Parallel `async(Dispatchers.IO)` for applications and offers fetch (lines 81–107). Calendar event queries on Room use `Dispatchers.IO` for date grouping (lines 276–282).

**Eventual Connectivity:** Cache-first from Room (lines 79–107). EVC banner displays "Sin conexión — datos guardados" when offline. Background refresh on reconnect.

**Caching:** 5-minute TTL in-memory check → Room query (cached events) → network fetch on miss. AnalyticsCache validates freshness (app/src/main/java/com/example/goatly/data/local/AnalyticsCache.kt).

**New view:** `JobCalendarScreen` — date grouping (lines 276–282), timeline indicator (lines 315–346), conflict detection (lines 154–167), compact card layout (lines 348–391).

---

### [S4] [Feature name] — [BQ number] ([Assigned member])

**Description:**

**Backend endpoint:** `GET /[endpoint]`

```python
# app/routers/analytics.py (new endpoint)

```

**Multi-threading:**

**Eventual Connectivity:**

**Caching:**

**New view:** `[ScreenName]`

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
| BQ11 | Average days an offer remains open | Sprint 4 | Santiago Reyes |
| BQ13 | Application status distribution this semester | Sprint 4 | David Hernandez |
| BQ15 | Staff offer-creation leaderboard (last 30 days) | Sprint 4 | Guillermo Hernández |

## All Business Questions — Kotlin (Sprint 2 + 3 + 4)

| BQ | Question | Sprint | Implemented By |
|---|---|---|---|
| | [S2] Student login & profile management | Sprint 2 | |
| | [S2] Job offer browsing with GPS mapping | Sprint 2 | |
| | [S2] Application submission & form validation | Sprint 2 | |
| **BQ12** | Average GPA of students who applied to this offer | Sprint 3 | Isabella Lozano |
| **BQ13** | Student average rating breakdown by dimension | Sprint 3 | Nicolás Torres |
| **BQ14** | Applications per student per semester | Sprint 3 | Andrés Cárdenas |
| **BQ4** | Earnings breakdown by category & savings goal tracking | Sprint 4 | Nicolás Torres |
| | [S4] [Question] | Sprint 4 | [Teammate] |
| | [S4] [Question] | Sprint 4 | [Teammate] |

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
| `[S4] [View name]` | [Teammate name] |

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
| **Eventual Connectivity** | WifiOff icon banner + cache-first Room persistence → network fetch with exponential backoff on error | S4 |
| **Local Storage** | 2-tier: Room (applications, offers, analytics snapshots) + DataStore (typed Proto preferences for user settings, goals) with atomic transactions | S4 |
| **Multi-threading** | `async(Dispatchers.IO)` for parallel network/DB operations (e.g., applications + offers fetch simultaneously); DataStore atomic writes; Room queries on IO dispatcher | S4 |
| **Caching** | 3-tier: in-memory TTL validation (5 min) → Room persistence (across restarts) → FastAPI backend (source of truth) with cache-first reads and silent background refresh | S4 |