# Sprint 3

# Implemented Business Questions

> These BQs are **different** from the ones implemented in Sprint 2. Each team member implements one BQ for this sprint.

| # | Business Question | Type | Rationale | Implemented By | Platform |
| --- | --- | --- | --- | --- | --- |
| BQ7 | What is the average time (in days) between a job offer being published and receiving its first application? | Type 2 | This metric reveals how attractive and visible a job posting is to students. A long average response time may indicate low visibility or poor offer description quality. The system aggregates timestamps from the `offers` and `applications` tables to compute this per-offer metric, helping staff optimize how and when they publish opportunities. | Santiago Reyes | Flutter |
| BQ8 | Which academic programs (careers) have the highest offer-to-application conversion rate? | Type 2 | Understanding which programs are most actively engaging with available job offers allows staff to tailor future postings and target underrepresented groups. The system cross-references student career data in the `users` table with application records to compute conversion ratios per program, helping the institution understand engagement by academic discipline. | David Hernandez | Flutter |
| BQ9 | What percentage of applicants per job offer have a GPA above 4.0? | Type 2 | This question complements BQ2 (average GPA) by surfacing the distribution of high-performing applicants per offer. It gives staff a sharper lens to assess the academic quality of their applicant pool and adjust offer requirements accordingly. Computed from the `applications` table filtered by GPA threshold and grouped by offer. | Guillermo Hernández | Flutter |
| BQ10 | How many applications does each student submit on average per semester? | Type 2 | This engagement metric helps the institution understand student behavior on the platform. A very low average may indicate poor discoverability or lack of interest; a very high average may suggest students are applying indiscriminately. Derived from aggregating application counts in the `applications` table grouped by student and semester. | Andrés Cárdenas Layton | Flutter |
| BQ11 | What is the most common rejection reason for applications per job offer? | Type 2 | Identifying recurring rejection patterns helps staff understand whether offers attract the right profiles. It can also surface feedback opportunities for students. The system aggregates rejection reasons stored in application status change records, grouped by offer. | Isabella Lozano | Flutter |

---

# Implemented Features

## Flutter — Staff App

All features from Sprint 2 are carried forward. New Sprint 3 features are marked.

### a. Staff Login with Biometric Authentication
Secure login via institutional credentials (email + password) with optional biometric unlock using Flutter's `local_auth` package.

### b. Job Offer Creation
Staff creates new job offers with title, description, requirements, deadline, salary, and GPS location. Published via `POST /offers` through the FastAPI backend.

### c. Applicant List View per Offer
Staff views the list of students who applied to a specific offer, with name, career, semester, GPA, and status badge.

### d. Applicant Filtering (GPA, Semester, Career)
Staff filters applicants dynamically per offer using multi-criteria filters. Queries are sent to the backend with optional query parameters.

### e. Application Acceptance Rate Dashboard (BQ3)
Visual analytics dashboard showing acceptance/rejection/pending breakdown per offer using a progress-bar card layout.

### f. GPA Analytics Dashboard (BQ2)
Per-offer GPA analytics: average, minimum, and maximum GPA of applicants, with color-coded cards (green ≥ 4.0, yellow 3.5–4.0, red < 3.5).

### g. Offer Edit & Delete
Staff edits or deletes existing job offers via `PUT /offers/{id}` and `DELETE /offers/{id}`. Cascade deletion removes all associated applications.

### h. Smart Offer Insights
Auto-computed KPIs: total offers, total applications, acceptance rate, most/least popular offer. Fetched via `GET /analytics/insights`.

### i. Application Search
Full-text search across all offers simultaneously. Queries backend via `GET /applications/search?q=`. Results ordered by GPA descending.

### j. Offer Deadline Tracker
Context-aware deadline classifier: "Abierta", "Cierra pronto", "Expirada" badges computed from current time vs. deadline. Offers auto-sorted by urgency.

### k. Top Applicants Leaderboard
Ranked leaderboard of all applicants by GPA, deduplicated across offers. Gold/silver/bronze medals for top 3. Fetched via `GET /analytics/top-applicants`.

### l. Push Alert Notifications
OS-level push notifications for application status changes and new offer publications using `flutter_local_notifications`.

### m. Student Rating After Job Completion
5-star rating system with sub-categories (Puntualidad, Calidad del trabajo, Actitud). Persisted locally and synced via `PATCH /applications/{id}/status`.

### n. User Profile & Theme Adaptation
Staff manages profile and preferences (dark mode, language) via `GET/PUT /users/me`. UI adapts in real time.

### o. **[NEW S3]** Offline Offer Browsing with Local Cache
Offers previously fetched are persisted locally using `shared_preferences` + JSON serialization. If the network is unavailable, the staff app displays the last known list of offers with a subtle offline indicator banner.

### p. **[NEW S3]** BQ7 — Time-to-First-Application Dashboard
New analytics screen showing, per offer, the average number of days between publication and the first application received. Data served by `GET /analytics/time-to-first-application`.

### q. **[NEW S3]** BQ8 — Career Conversion Rate Dashboard
New analytics screen showing offer-to-application conversion rates by academic program. Data served by `GET /analytics/career-conversion-rate`.

### r. **[NEW S3]** BQ9 — High-GPA Applicant Percentage per Offer
New analytics card integrated into the GPA dashboard showing the percentage of applicants with GPA ≥ 4.0 per offer. Data served by `GET /analytics/high-gpa-percentage`.

### s. **[NEW S3]** BQ10 — Applications per Student per Semester
New analytics screen showing average application volume per student grouped by semester. Data served by `GET /analytics/applications-per-student`.

### t. **[NEW S3]** BQ11 — Most Common Rejection Reason per Offer
New analytics screen surfacing the most frequent rejection reason per offer. Computed from the backend rejection reason field.

---

## Kotlin — Student App

> *(To be documented by the Kotlin team)*

### a. ...

### b. ...

---

# Eventual Connectivity Strategies

## Flutter — Staff App

The Flutter Staff App is designed with an **offline-aware architecture**. Since this is a staff-facing tool (professors and administrators), the most critical connectivity scenario is being able to browse existing data (offers, applicant lists, analytics) even when temporarily offline. Write operations (creating/editing offers, changing application status) are queued and synced once connectivity is restored.

The table below summarizes the connectivity strategy per feature:

| Feature | Connectivity Scenario | Strategy |
| --- | --- | --- |
| a. Staff Login | User tries to log in offline | **Requires network**: JWT auth calls the FastAPI backend. If no internet, a SnackBar informs the user. No offline fallback for first login. |
| b. Biometric Login | Returning user opens app offline | **Token-based offline unlock**: The JWT access token is stored in memory; the refresh token is persisted securely via `flutter_secure_storage`. If a valid non-expired token exists and biometric auth succeeds, the user is admitted without a network call. |
| c. Offer Listing | Staff opens the offers screen offline | **Cache-first**: Offers are persisted locally via `shared_preferences` (JSON-encoded list) after every successful network fetch. On load, the app checks connectivity: if offline, it reads from the local cache and shows an offline banner. |
| d. Offer Creation | Staff creates an offer while offline | **Queued write**: The new offer payload is serialized and stored in a local pending-operations queue (JSON in `shared_preferences`). A `ConnectivityService` listener detects network restoration and flushes the queue automatically via `POST /offers`. |
| e. Offer Edit & Delete | Staff edits/deletes while offline | **Queued write**: Same pending-operations queue strategy. The operation type (PUT/DELETE), offer ID, and payload are stored. Queue is flushed on reconnection. |
| f. Applicant List View | Staff views applicants offline | **Cache-first per offer**: Applicant lists are cached locally keyed by offer ID after first load. Offline access returns the cached list with a stale-data notice. |
| g. Application Status Update (Accept/Reject) | Staff changes status offline | **Queued write**: Status change is stored locally with a pending flag. The student's local record is updated optimistically. Sync occurs when connectivity resumes. |
| h. Analytics Dashboards (BQ2, BQ3, BQ7–BQ11) | Staff opens analytics while offline | **Cache-first**: Last analytics payload per endpoint is cached in `shared_preferences`. If offline, cached data is rendered with a timestamp label ("Last updated: X"). If no cache exists, an empty-state screen prompts the user to reconnect. |
| i. Push Notifications | Device loses connectivity mid-session | **Handled by OS**: `flutter_local_notifications` dispatches local (device-side) notifications without a network. Remote push notifications (server-triggered) are queued by the FCM infrastructure and delivered when connectivity is restored. |
| j. Profile & Preferences | Staff edits preferences offline | **Optimistic local update**: Changes are applied immediately in the ViewModel and persisted locally. A `PUT /users/me` call is enqueued; it is sent when the network is available. |

### Connectivity Scenarios

| Scenario Name | First use with no internet connection |
| --- | --- |
| **Quality Attributes** | Eventual connectivity, resilience |
| **App Status & Context** | The staff app is launched for the first time without internet access. No JWT token is present. |
| **Systemic Reaction** | Login screen is shown. The network call to `POST /auth/login` fails. A SnackBar message informs the user: "No hay conexión a internet. Por favor, inténtalo más tarde." The app does not crash and remains on the login screen. |

| Scenario Name | Returning user opens app offline with a valid cached token |
| --- | --- |
| **Quality Attributes** | Availability, resilience, usability |
| **App Status & Context** | The staff member had previously logged in. The app is reopened without internet. A valid non-expired JWT is stored in `flutter_secure_storage`. |
| **Systemic Reaction** | Biometric prompt is shown. On success, the user is admitted. The home screen loads the cached offer list from `shared_preferences`. A top banner displays: "Modo sin conexión — mostrando datos guardados." The app resumes normal navigation with cached data. |

| Scenario Name | Staff creates an offer offline |
| --- | --- |
| **Quality Attributes** | Eventual connectivity, data durability |
| **App Status & Context** | Staff is filling out the offer creation form. Connectivity is lost before submission. |
| **Systemic Reaction** | On form submission, the `ConnectivityService` detects no network. The payload is serialized to JSON and pushed into the `pending_operations` queue in `shared_preferences`. A confirmation message is shown: "Oferta guardada localmente. Se publicará cuando tengas conexión." When connectivity is restored, the `SyncService` picks up the queued operation and sends `POST /offers`, then clears the entry from the queue. |

| Scenario Name | Network restored after offline session |
| --- | --- |
| **Quality Attributes** | Consistency, data integrity |
| **App Status & Context** | Staff was offline. Multiple writes (offer edits, status changes) were queued locally. Connectivity is restored. |
| **Systemic Reaction** | The `ConnectivityService` stream emits a `connected` event. The `SyncService` iterates the pending-operations queue in order (FIFO), sends each HTTP request to the backend, and removes successful entries from the queue. If a request fails (e.g., conflict), the error is logged and the user is notified with a dismissible banner per failed operation. |

---

## Kotlin — Student App

> *(To be documented by the Kotlin team)*

---

# Local Storage Strategies

## Flutter — Staff App

The Flutter Staff App uses a **two-tier local storage architecture**: a key-value store for lightweight data and a structured JSON cache for lists and analytics payloads.

### Tier 1: `shared_preferences` (Key-Value JSON Cache)

Used for caching server responses and persisting lightweight user-facing data.

**Stored keys:**

| Key | Content | Format |
| --- | --- | --- |
| `cached_offers` | Last fetched list of all offers | JSON array (serialized `List<OfferModel>`) |
| `cached_applicants_{offerId}` | Applicant list per offer | JSON array (serialized `List<ApplicantModel>`) |
| `cached_analytics_{endpoint}` | Last analytics payload per BQ endpoint | JSON object |
| `cached_offers_timestamp` | When the offers cache was last updated | ISO 8601 string |
| `pending_operations` | Queue of unsynced write operations | JSON array of `PendingOperation` objects |
| `user_preferences` | Dark mode, language | JSON object |

**Cache invalidation policy:** Caches are refreshed on every successful network fetch. There is no TTL-based expiry — the app always prefers fresh server data when connected and falls back to cache only when offline.

### PendingOperation Model

```dart
class PendingOperation {
  final String id;         // UUID for deduplication
  final String method;     // "POST", "PUT", "DELETE", "PATCH"
  final String endpoint;   // e.g. "/offers", "/offers/123"
  final Map<String, dynamic>? body;
  final DateTime createdAt;
}
```

The queue is serialized as a JSON array and stored under `pending_operations`. The `SyncService` processes entries in FIFO order on connectivity restoration.

### Tier 2: `flutter_secure_storage` (Encrypted Key-Value)

Used exclusively for sensitive authentication data.

| Key | Content |
| --- | --- |
| `jwt_access_token` | Current JWT access token |
| `jwt_refresh_token` | Refresh token for silent re-authentication |
| `token_expiry` | Token expiration timestamp |

`flutter_secure_storage` uses Android Keystore (Android) and iOS Keychain (iOS), ensuring tokens are encrypted at rest and never accessible to other apps.

### CRUD Operations (Cache Layer)

```dart
// Save offers to cache
Future<void> cacheOffers(List<OfferModel> offers) async {
  final prefs = await SharedPreferences.getInstance();
  final json = jsonEncode(offers.map((o) => o.toJson()).toList());
  await prefs.setString('cached_offers', json);
  await prefs.setString('cached_offers_timestamp', DateTime.now().toIso8601String());
}

// Load offers from cache
Future<List<OfferModel>?> getCachedOffers() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('cached_offers');
  if (raw == null) return null;
  final list = jsonDecode(raw) as List;
  return list.map((e) => OfferModel.fromJson(e)).toList();
}

// Queue a pending operation
Future<void> enqueuePendingOperation(PendingOperation op) async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('pending_operations') ?? '[]';
  final queue = (jsonDecode(raw) as List)
      .map((e) => PendingOperation.fromJson(e))
      .toList();
  queue.add(op);
  await prefs.setString('pending_operations', jsonEncode(queue.map((e) => e.toJson()).toList()));
}
```

### Storage Summary

| Type | Technology | Purpose |
| --- | --- | --- |
| Offer & applicant cache | `shared_preferences` (JSON) | Offline browsing of existing data |
| Analytics cache | `shared_preferences` (JSON) | Offline dashboard rendering |
| Pending operations queue | `shared_preferences` (JSON) | Eventual write sync |
| Auth tokens | `flutter_secure_storage` | Secure credential persistence for biometric re-auth |
| User preferences | `shared_preferences` (JSON) | Dark mode, language across sessions |

---

## Kotlin — Student App

> *(To be documented by the Kotlin team)*

---

# Caching Strategies

## Flutter — Staff App

The Flutter app implements a **cache-first read strategy** combined with a **background refresh pattern**. This ensures the UI is always responsive (no blocking spinners for cached data) while silently staying up to date when online.

### Cache-First Read Pattern

When any screen loads data, the following sequence is followed:

1. **Check local cache** (`shared_preferences`) — If valid cached data exists, render it immediately.
2. **Trigger background network refresh** — Fetch fresh data from the FastAPI backend asynchronously.
3. **Update UI on success** — Once the background fetch completes, the ViewModel emits the updated state and the UI re-renders.

```dart
Future<List<OfferModel>> getOffers() async {
  // Step 1: Return cached data immediately
  final cached = await _cacheService.getCachedOffers();
  if (cached != null) {
    _refreshOffersInBackground(); // Step 2: non-blocking
    return cached;
  }

  // Step 3: No cache — fetch from server (first launch / cache cleared)
  final offers = await _apiService.fetchOffers();
  await _cacheService.cacheOffers(offers);
  return offers;
}

void _refreshOffersInBackground() {
  _apiService.fetchOffers().then((offers) async {
    await _cacheService.cacheOffers(offers);
    notifyListeners(); // Update UI with fresh data
  }).catchError((_) {
    // Silent failure — cached data remains displayed
  });
}
```

### Image Caching with `cached_network_image`

All profile photos and offer-related images use the `cached_network_image` package for automatic disk + memory caching.

```dart
CachedNetworkImage(
  imageUrl: offer.imageUrl ?? '',
  fit: BoxFit.cover,
  placeholder: (context, url) => const CircularProgressIndicator(),
  errorWidget: (context, url, error) => const Icon(Icons.business_center),
)
```

This eliminates repeated network calls for the same image and ensures photos are visible offline once loaded.

### Analytics Cache

Each analytics endpoint (`/analytics/acceptance-rate`, `/analytics/gpa-by-offer`, `/analytics/time-to-first-application`, etc.) has its own cache key in `shared_preferences`. The cache is updated after every successful API call. Cached analytics are served with a "Última actualización: [timestamp]" label so staff can assess data freshness.

### Key Design Principles

1. **No periodic polling** — The app never polls the server on a timer. Refreshes are triggered by user navigation events only.
2. **Fire-and-forget background sync** — Background refreshes do not block the UI thread.
3. **Graceful degradation** — If both cache and network are unavailable, an empty-state screen with a retry button is shown.
4. **Force refresh** — A pull-to-refresh gesture bypasses the cache and forces a direct server fetch.

---

## Kotlin — Student App

> *(To be documented by the Kotlin team)*

---

# Multi-Threading Strategies

## Flutter — Staff App

Flutter uses Dart's single-threaded event loop with `async`/`await` for concurrency. The app employs several patterns to keep the UI thread responsive while heavy I/O operations run asynchronously.

### Async/Await — All I/O Operations

Every API call, cache read/write, and file operation is `async` and never blocks the main isolate.

```dart
// Async API call — does not block UI
Future<List<OfferModel>> fetchOffers() async {
  final response = await _dio.get('/offers');
  return (response.data as List)
      .map((e) => OfferModel.fromJson(e))
      .toList();
}

// Async cache write
Future<void> cacheOffers(List<OfferModel> offers) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('cached_offers', jsonEncode(offers.map((o) => o.toJson()).toList()));
}
```

### Fire-and-Forget Background Refresh

Background cache refresh methods are intentionally **not awaited**, allowing the UI to remain responsive while fresh data loads silently.

```dart
void _refreshOffersInBackground() {
  // Not awaited — runs concurrently with UI rendering
  _apiService.fetchOffers().then((offers) {
    _cacheService.cacheOffers(offers);
    notifyListeners();
  }).catchError((_) {});
}
```

### Stream-Based Connectivity Monitoring

A `StreamSubscription` on the `connectivity_plus` package monitors network state changes in real time. When the device reconnects, the `SyncService` is triggered to flush the pending-operations queue.

```dart
_connectivitySubscription = Connectivity().onConnectivityChanged.listen(
  (List<ConnectivityResult> results) {
    final isNowOnline = !results.contains(ConnectivityResult.none);
    if (!_wasOnline && isNowOnline) {
      _syncService.flushPendingOperations(); // fires on reconnect
      notifyListeners();
    }
    _wasOnline = isNowOnline;
  }
);
```

### FutureBuilder / ChangeNotifier for Reactive UI

All screens use `FutureBuilder` or `Consumer<ViewModel>` (Provider package) to react to async state changes without blocking the main thread.

```dart
FutureBuilder<List<OfferModel>>(
  future: offerViewModel.getOffers(),
  builder: (context, snapshot) {
    if (snapshot.connectionState == ConnectionState.waiting) {
      return const CircularProgressIndicator();
    }
    if (snapshot.hasError) return ErrorWidget(snapshot.error!);
    return OfferListView(offers: snapshot.data!);
  },
)
```

### Sync Queue Processing — Sequential Async Loop

The `SyncService` processes the pending-operations queue sequentially using `async`/`await` in a loop to avoid race conditions and guarantee FIFO ordering.

```dart
Future<void> flushPendingOperations() async {
  final ops = await _cacheService.getPendingOperations();
  for (final op in ops) {
    try {
      await _apiService.execute(op); // await each op in order
      await _cacheService.removePendingOperation(op.id);
    } catch (e) {
      _notifyUserOfSyncError(op, e);
    }
  }
}
```

### Threading Model Summary

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| **Async/Await** | All API calls, cache reads/writes | Non-blocking I/O |
| **Fire-and-Forget** | Background cache refresh | UI-responsive silent data refresh |
| **Streams** | Connectivity monitoring | Real-time network state detection |
| **FutureBuilder / Consumer** | UI layer | Reactive, lifecycle-safe rendering |
| **Sequential async loop** | Pending-operations sync | FIFO queue flush without race conditions |

---

## Kotlin — Student App

> *(To be documented by the Kotlin team)*

---

# Ethics Video

[Link to the Ethics Video](#) *(add link here before deadline)*