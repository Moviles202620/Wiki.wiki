<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3</h1>
<h1>Implemented Business Questions</h1>
<blockquote>
<p>These BQs are <strong>different</strong> from the ones implemented in Sprint 2. Each team member implements one BQ for this sprint.</p>
</blockquote>

# Implemented Business Questions
| # | Business Question | Type | Rationale | Implemented By | Platform |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **BQ7** | What is the average time (in days) between a job offer being published and receiving its first application? | Type 2 | This metric reveals how attractive and visible a job posting is to students. A long average response time may indicate low visibility or poor offer description quality. The system aggregates timestamps from the offers and applications tables. | Santiago Reyes | Flutter |
| **BQ9** | What percentage of applicants per job offer have a GPA above 4.0? | Type 2 | This question complements BQ2 by surfacing the distribution of high-performing applicants. It gives staff a sharper lens to assess the academic quality of their applicant pool and adjust offer requirements accordingly. | David Hernandez | Flutter |
| **BQ10** | How many applications does each student submit on average per semester? | Type 2 | This engagement metric helps the institution understand student behavior. A very low average may indicate poor discoverability; a very high average may suggest students are applying indiscriminately. | Guillermo Hernández| Flutter |
| **BQ12** | What is the average GPA of students who have applied to this offer? | Type 2 | This question allows the student to assess the academic competitiveness of a specific job offer before applying. The system fetches aggregated GPA data from GET /analytics/gpa-by-offer, filters by the current offer ID, and displays the average GPA and total number of applicants directly in the OfferDetailScreen. Connects to the FastAPI backend via Retrofit. | Isabella Lozano | Kotlin |
| **BQ13** | What is the student's average rating broken down by evaluation dimension (overall, punctuality, quality, attitude)? | Type 2 | Allows the student to understand which performance dimension they excel at or need to improve. Computed locally from Room to ensure full offline functionality. | Nicolás Torres | Kotlin |
| **BQ14** | How many applications does each student submit on average per semester? | Type 2 | This engagement metric helps the institution understand student behavior per academic stage. A very low average may indicate poor discoverability; a very high average may suggest students are applying indiscriminately. Computed via GROUP BY semester on the applications table. | Andrés Cárdenas | Kotlin |
---

# Implemented Features

## Flutter — Staff App

All features from Sprint 2 are carried forward. New Sprint 3 features are marked.

### a. Staff Login with Biometric Authentication
Secure login via institutional credentials (email + password) with optional biometric unlock using Flutter's local_auth package.

### b. Job Offer Creation
Staff creates new job offers with title, description, requirements, deadline, salary, and GPS location. Published via POST /offers through the FastAPI backend.

### c. Applicant List View per Offer
Staff views the list of students who applied to a specific offer, with name, career, semester, GPA, and status badge.

### d. Applicant Filtering (GPA, Semester, Career)
Staff filters applicants dynamically per offer using multi-criteria filters. Queries are sent to the backend with optional query parameters.

### e. Application Acceptance Rate Dashboard (BQ3)
Visual analytics dashboard showing acceptance/rejection/pending breakdown per offer using a progress-bar card layout.

### f. GPA Analytics Dashboard (BQ2)
Per-offer GPA analytics: average, minimum, and maximum GPA of applicants, with color-coded cards (green ≥ 4.0, yellow 3.5–4.0, red < 3.5).

### g. Offer Edit & Delete
Staff edits or deletes existing job offers via PUT /offers/{id} and DELETE /offers/{id}. Cascade deletion removes all associated applications.

### h. Smart Offer Insights
Auto-computed KPIs: total offers, total applications, acceptance rate, most/least popular offer. Fetched via GET /analytics/insights.

### i. Application Search
Full-text search across all offers simultaneously. Queries backend via GET /applications/search?q=. Results ordered by GPA descending.

### j. Offer Deadline Tracker
Context-aware deadline classifier: "Abierta", "Cierra pronto", "Expirada" badges computed from current time vs. deadline. Offers auto-sorted by urgency.

### k. Top Applicants Leaderboard
Ranked leaderboard of all applicants by GPA, deduplicated across offers. Gold/silver/bronze medals for top 3. Fetched via GET /analytics/top-applicants.

### l. Push Alert Notifications
OS-level push notifications for application status changes and new offer publications using flutter_local_notifications.

### m. Student Rating After Job Completion
5-star rating system with sub-categories (Puntualidad, Calidad del trabajo, Actitud). Persisted locally and synced via PATCH /applications/{id}/status.

### n. User Profile & Theme Adaptation
Staff manages profile and preferences (dark mode, language) via GET/PUT /users/me. UI adapts in real time.

### o. **[NEW S3]** Offline Offer Browsing with Local Cache
Offers previously fetched are persisted locally using shared_preferences + JSON serialization. If the network is unavailable, the staff app displays the last known list of offers with a subtle offline indicator banner.

### p. **[NEW S3]** BQ7 — Time-to-First-Application Dashboard
New analytics screen showing, per offer, the average number of days between publication and the first application received. Data served by GET /analytics/time-to-first-application.

### r. **[NEW S3]** BQ9 — High-GPA Applicant Percentage per Offer
New analytics card integrated into the GPA dashboard showing the percentage of applicants with GPA ≥ 4.0 per offer. Data served by GET /analytics/high-gpa-percentage.

### s. **[NEW S3]** BQ10 — Applications per Student per Semester
New analytics screen showing average application volume per student grouped by semester. Data served by GET /analytics/applications-per-student.

### t. **[NEW S3]** LRU In-Memory Cache for Analytics (Guillermo Hernández)
A `LinkedHashMap`-based LRU cache with capacity 10 sits as the fastest cache tier for all analytics screens. Analytics payloads served from RAM in microseconds on repeat visits within the same session.

### u. **[NEW S3]** Search History with SQLite (Guillermo Hernández)
Successful application searches are persisted to a local SQLite database via sqflite. When offline, the app serves the last cached result for the same query. A "Búsquedas recientes" section shows the last 10 queries on the search screen. Entries older than 7 days are pruned automatically on app start.


---

## Kotlin — Student App

All features from Sprint 2 are carried forward. New Sprint 3 features are marked.

### a. Student Login with JWT Authentication
Login flow with email/password validation. Email must follow the @uniandes.edu.co format. Button is disabled when fields are empty. JWT token is stored in memory via the TokenManager Singleton and persisted in SharedPreferences for biometric re-authentication. Staff accounts are blocked with a redirect message.

### b. Student Registration with Career Dropdown
Full registration flow with role selector (student/staff), dropdown with all 42 official Uniandes undergraduate programs, and real-time red error validation per field. Staff registration redirects the user with an informational message.

### c. Job Offer Listing with Dynamic Filters
Offers are fetched from the public GET /offers endpoint and displayed in a card list. Category filters are generated dynamically from backend data. A bottom sheet allows filtering by distance (500m / 1km / 2km / 5km), toggling remote offers, and sorting by closest/farthest using Haversine distance calculation.

### d. Offer Detail with OSMDroid Map and GPS
Full offer detail screen with OSMDroid map showing the offer location and the student's real-time position. Continuous GPS tracking via requestLocationUpdates (every 3s, minimum 5m displacement). Haversine-based distance calculation shown below the map.

### e. Apply to Offer with Application Form
Students apply to offers through a dialog with fields for name, career, semester (1–12), GPA (0.0–5.0), availability dropdown (flexible/fixed/part-time), and motivation letter. All fields are validated in real time with red error messages.

### f. Biometric Authentication
Returning students are prompted with BiometricPrompt on app launch if a valid JWT is stored. On success, the session is restored without requiring email/password re-entry.

### g. **[S2]** My Applications — Offline-Ready Application History (Nicolás Torres)
`MyApplicationsScreen` displays all the student's submitted applications fetched via GET /applications. Each card shows offer title, status badge, date, GPA, and career. A status filter allows narrowing the list. Every successful network fetch persists the results to a Room database, so if connectivity is lost the screen automatically serves the cached data with an amber offline banner. A live search bar filters by offer title or career using a reactive `Flow + debounce` pipeline. A "MI DESEMPEÑO" card appears at the top when the student has completed rated jobs, showing their average performance breakdown (BQ3).

### h. **[S2]** Student Profile, Edit Profile & Change Password (Nicolás Torres)
`StudentProfileScreen` shows the student's current information fetched via GET /users/me. `EditProfileScreen` allows updating name and department via PUT /users/me. `ChangePasswordScreen` allows changing the password via PATCH /users/me/password. Every successful load or edit persists profile data to DataStore, so if the screen is opened without connectivity it displays the locally saved data instead of an error. All network calls run on `Dispatchers.IO` via `withContext`.

### i. **[NEW S3]** Password Strength Indicator
Real-time password strength checklist displayed below the password field in the RegisterScreen. Each rule is shown in red when not met and green when satisfied. Rules: at least 8 characters, one uppercase letter, one lowercase letter, one number, one special character, no spaces, no emojis. The register button is only enabled when all rules pass.

### j. **[NEW S3]** Calendar Synchronization with Offline Queue
When applying to an offer, the student can toggle "Agregar al calendario" in the application dialog. If enabled, the app runs two parallel coroutines (async/await): one sends the POST /applications request to the backend, and the other inserts a native calendar event via the Android Calendar API (CalendarContract). If no calendar is available or the device is offline, the event is serialized to JSON and stored in a SharedPreferences queue (pending_calendar_events). When connectivity is restored, CalendarSyncManager.syncPendingEvents() flushes the queue automatically. The OfferDetailScreen shows a green banner ("Agregado a tu calendario") if the event was inserted successfully, or a yellow banner ("Sincronización pendiente") if it is queued.

### k. **[NEW S3]** In-Memory Offer Cache
The OfferCache Singleton stores the last successful GET /offers response in memory with a 5-minute TTL. On subsequent loads within the TTL window, offers are served from memory without a network call. If the network fails and the TTL has expired, the last known cached list is served as a stale fallback. Only if the cache is completely empty does the app fall back to the MockOfferRepository.

### l. **[NEW S3]** BQ12 — Average GPA of Applicants per Offer (Isabella Lozano)
Answers the business question: "What is the average GPA of students who have applied to this offer?" Displayed in OfferDetailScreen as a COMPETENCIA card showing the average GPA (X.XX / 5.0) and total number of applicants. Data fetched from GET /analytics/gpa-by-offer via Retrofit, filtered by the current offer ID. The card only appears when the offer has at least one applicant with a recorded GPA.

### m. **[NEW S3]** BQ3 (Student) — Performance Breakdown Dashboard (Nicolás Torres)
Answers the business question: "What is the student's average rating by evaluation dimension?" The `MyApplicationsScreen` shows a "MI DESEMPEÑO" card when completed-and-rated applications exist. It displays four average scores (overall, punctuality, quality, attitude) with color coding (green ≥ 4.5, yellow ≥ 3.5, red < 3.5). Computed entirely offline via a Room SQL query (`getRatingBreakdown`) that aggregates only completed applications with a non-null rating.

### n. **[NEW S3]** Room Database for Offer Caching (Isabella Lozano)
Offers fetched from GET /offers are persisted to a Room database (GoatlyDatabase) after every successful network call. If the network fails and the in-memory cache is expired or empty, the app serves the last known offer list from Room. This provides a two-level fallback: in-memory cache (5-min TTL) → Room database → MockOfferRepository.

### o. **[NEW S3]** Offline Session Restore (Isabella Lozano)
When the app is reopened without internet, TokenManager.getUserProfile() restores the user's profile from SharedPreferences instead of calling GET /users/me. This prevents the session from being cleared due to a network failure, allowing the student to continue using the app with cached data.

### p. **[NEW S3]** Biometric Double Authentication (Andrés Cárdenas)
Returning students are prompted with `BiometricPrompt` on app launch if a valid JWT is stored in `SharedPreferences`. On success, `restoreSession()` calls `GET /users/me` on `Dispatchers.IO` to restore the user account before navigating to the home screen — ensuring the UI always has a fully loaded user. If biometric auth is cancelled or the token is invalid, the token is cleared and the standard login screen is shown. On explicit logout, `TokenManager.clear()` removes the token so the next launch requires full email/password login.

### q. **[NEW S3]** BQ13 — Average Applications per Semester (Andrés Cárdenas)
Answers the business question: *"How many applications does each student submit on average per semester?"* Displayed in `MyApplicationsScreen` as a new "APLICACIONES POR SEMESTRE" card. Data is fetched via `GET /applications/bq/avg-per-semester` in a third parallel `async` coroutine inside `ApplicationsViewModel.load()`, running concurrently with the applications and top-offers fetches. Each row shows the semester number, number of students, and average applications per student.

---

# Eventual Connectivity Strategies

## Flutter — Staff App

The Flutter Staff App is designed with an **offline-aware architecture**. Since this is a staff-facing tool (professors and administrators), the most critical connectivity scenario is being able to browse existing data (offers, applicant lists, analytics) even when temporarily offline. Write operations (creating/editing offers, changing application status) are queued and synced once connectivity is restored.

The table below summarizes the connectivity strategy per feature:

| Feature | Connectivity Scenario | Strategy |
| --- | --- | --- |
| a. Staff Login | User tries to log in offline | **Requires network**: JWT auth calls the FastAPI backend. If no internet, a SnackBar informs the user. No offline fallback for first login. |
| b. Biometric Login | Returning user opens app offline | **Token-based offline unlock**: The JWT access token is stored in memory; the refresh token is persisted securely via flutter_secure_storage. If a valid non-expired token exists and biometric auth succeeds, the user is admitted without a network call. |
| c. Offer Listing | Staff opens the offers screen offline | **Cache-first**: Offers are persisted locally via shared_preferences (JSON-encoded list) after every successful network fetch. On load, the app checks connectivity: if offline, it reads from the local cache and shows an offline banner. |
| d. Offer Creation | Staff creates an offer while offline | **Queued write**: The new offer payload is serialized and stored in a local pending-operations queue (JSON in shared_preferences). A ConnectivityService listener detects network restoration and flushes the queue automatically via POST /offers. |
| e. Offer Edit & Delete | Staff edits/deletes while offline | **Queued write**: Same pending-operations queue strategy. The operation type (PUT/DELETE), offer ID, and payload are stored. Queue is flushed on reconnection. |
| f. Applicant List View | Staff views applicants offline | **Cache-first per offer**: Applicant lists are cached locally keyed by offer ID after first load. Offline access returns the cached list with a stale-data notice. |
| g. Application Status Update (Accept/Reject) | Staff changes status offline | **Queued write**: Status change is stored locally with a pending flag. The student's local record is updated optimistically. Sync occurs when connectivity resumes. |
| h. Analytics Dashboards (BQ2, BQ3, BQ7–BQ11) | Staff opens analytics while offline | **Cache-first**: Last analytics payload per endpoint is cached in shared_preferences. If offline, cached data is rendered with a timestamp label ("Last updated: X"). If no cache exists, an empty-state screen prompts the user to reconnect. |
| i. Push Notifications | Device loses connectivity mid-session | **Handled by OS**: flutter_local_notifications dispatches local (device-side) notifications without a network. Remote push notifications (server-triggered) are queued by the FCM infrastructure and delivered when connectivity is restored. |
| j. Profile & Preferences | Staff edits preferences offline | **Optimistic local update**: Changes are applied immediately in the ViewModel and persisted locally. A PUT /users/me call is enqueued; it is sent when the network is available. |

### Connectivity Scenarios

| Scenario Name | First use with no internet connection |
| --- | --- |
| **Quality Attributes** | Eventual connectivity, resilience |
| **App Status & Context** | The staff app is launched for the first time without internet access. No JWT token is present. |
| **Systemic Reaction** | Login screen is shown. The network call to POST /auth/login fails. A SnackBar message informs the user: "No hay conexión a internet. Por favor, inténtalo más tarde." The app does not crash and remains on the login screen. |

| Scenario Name | Returning user opens app offline with a valid cached token |
| --- | --- |
| **Quality Attributes** | Availability, resilience, usability |
| **App Status & Context** | The staff member had previously logged in. The app is reopened without internet. A valid non-expired JWT is stored in flutter_secure_storage. |
| **Systemic Reaction** | Biometric prompt is shown. On success, the user is admitted. The home screen loads the cached offer list from shared_preferences. A top banner displays: "Modo sin conexión — mostrando datos guardados." The app resumes normal navigation with cached data. |

| Scenario Name | Staff creates an offer offline |
| --- | --- |
| **Quality Attributes** | Eventual connectivity, data durability |
| **App Status & Context** | Staff is filling out the offer creation form. Connectivity is lost before submission. |
| **Systemic Reaction** | On form submission, the ConnectivityService detects no network. The payload is serialized to JSON and pushed into the pending_operations queue in shared_preferences. A confirmation message is shown: "Oferta guardada localmente. Se publicará cuando tengas conexión." When connectivity is restored, the SyncService picks up the queued operation and sends POST /offers, then clears the entry from the queue. |

| Scenario Name | Network restored after offline session |
| --- | --- |
| **Quality Attributes** | Consistency, data integrity |
| **App Status & Context** | Staff was offline. Multiple writes (offer edits, status changes) were queued locally. Connectivity is restored. |
| **Systemic Reaction** | The ConnectivityService stream emits a connected event. The SyncService iterates the pending-operations queue in order (FIFO), sends each HTTP request to the backend, and removes successful entries from the queue. If a request fails (e.g., conflict), the error is logged and the user is notified with a dismissible banner per failed operation. |

---

## Kotlin — Student App

The Kotlin Student App is designed with an offline-aware architecture focused on the student's core flows: browsing offers, applying, and calendar synchronization. Read operations use local caches as the primary fallback. Write operations (calendar events) are queued locally and synced when connectivity is restored.

| Feature | Connectivity Scenario | Strategy |
| --- | --- | --- |
| Student Login | Student tries to log in offline | **Requires network**: POST /auth/login requires connectivity. If the call fails, a red error message is shown. No offline fallback for first login. |
| Session Restore (Biometric) | Returning student opens app offline | **Token-based offline unlock**: JWT is stored in SharedPreferences. If a valid token exists and biometric auth succeeds, the session is restored without a network call. |
| Offer Listing | Student opens home screen offline | **In-memory cache fallback**: OfferCache Singleton serves the last known list if the network call fails. If the cache is empty, MockOfferRepository provides placeholder data. |
| Apply to Offer | Student applies while offline | **Requires network**: POST /applications requires connectivity. If the call fails, an error message is shown. The application is not queued locally. |
| Calendar Sync | Student applies with calendar toggle enabled, device offline or no calendar found | **Offline queue**: The calendar event is serialized to JSON and stored in SharedPreferences under pending_calendar_events. CalendarSyncManager.syncPendingEvents() is called when the app detects connectivity restoration via ConnectivityManager. |
| Offer Detail | Student opens detail screen offline | **Cache-first**: Offer data is served from OfferCache if available. The screen renders normally with cached data. |
| My Applications | Student opens applications screen offline | **Network-first with Room fallback**: The ViewModel fetches from the API (retrying up to 3 times with exponential backoff on timeout). On failure, it serves Room-cached data with an amber offline banner. If Room is also empty, a descriptive error is shown. Implemented by Nicolás Torres. |
| Student Profile | Student opens profile screen offline | **DataStore fallback**: Profile data saved on the last successful load is served from DataStore. An offline banner is shown. Implemented by Nicolás Torres. |
| Change Password | Student changes password offline | **Requires network**: PATCH /users/me/password requires connectivity. Implemented by Nicolás Torres. |
| Session Restore (no network on reopen) | App reopened without internet after previous login | **Local profile fallback**: TokenManager.getUserProfile() reads the cached user profile from SharedPreferences. The session is restored without a network call. The student can browse cached offers normally. |

### Connectivity Scenarios

| Scenario Name | Student opens offer list with no internet connection |
| --- | --- |
| **Quality Attributes** | Availability, resilience |
| **App Status & Context** | The student opens StudentHomeScreen while offline. The GET /offers network call fails. |
| **Systemic Reaction** | ApiOfferRepository catches the exception. If OfferCache contains a valid or stale list, it is returned and rendered normally. If the cache is empty, MockOfferRepository provides placeholder offers. No crash occurs. The student can browse offers normally. |

| Scenario Name | Student applies to an offer with calendar sync enabled while offline |
| --- | --- |
| **Quality Attributes** | Eventual connectivity, data durability |
| **App Status & Context** | The student fills the application dialog with the calendar toggle enabled. The device has no internet or no Google Calendar configured. |
| **Systemic Reaction** | Two parallel coroutines launch: the backend coroutine fails (HttpException) and the calendar coroutine calls CalendarSyncManager.addOfferToCalendar(), which finds no primary calendar and enqueues the event in SharedPreferences. The yellow banner "Sincronización pendiente — se agregará cuando haya conexión" is shown in OfferDetailScreen. When connectivity is restored, syncPendingEvents() retries the calendar insert. |

| Scenario Name | Connectivity restored after offline calendar queue |
| --- | --- |
| **Quality Attributes** | Consistency, eventual connectivity |
| **App Status & Context** | One or more calendar events are queued in SharedPreferences. The device reconnects to the internet. |
| **Systemic Reaction** | CalendarSyncManager.syncPendingEvents() iterates the pending_calendar_events queue, attempts to insert each event into the native calendar via CalendarContract, and removes successfully synced entries from SharedPreferences. The OfferDetailScreen banner updates from yellow to green for successfully synced offers. |

| Scenario Name | Student opens My Applications with no internet connection |
| --- | --- |
| **Quality Attributes** | Availability, resilience |
| **App Status & Context** | The student opens MyApplicationsScreen while offline. The GET /applications network call fails. |
| **Systemic Reaction** | ApplicationsViewModel catches the exception and queries Room for cached data. If records exist, the screen renders normally with an amber "Sin conexión — mostrando datos guardados" banner. If Room is empty, a descriptive error message is shown. Implemented by Nicolás Torres. |

| Scenario Name | API call times out on My Applications |
| --- | --- |
| **Quality Attributes** | Resilience, fault tolerance |
| **App Status & Context** | Network is available but the API is slow. The GET /applications call times out. |
| **Systemic Reaction** | retryWithBackoff() retries the call up to 3 times with delays of 1 s, 2 s, and 4 s. If all attempts fail, the ViewModel falls back to Room-cached data. The student sees no error unless all retries are exhausted and the local cache is also empty. Implemented by Nicolás Torres. |

---

# Local Storage Strategies

## Flutter — Staff App

The Flutter Staff App uses a **two-tier local storage architecture**: a key-value store for lightweight data and a structured JSON cache for lists and analytics payloads.

### Tier 1: shared_preferences (Key-Value JSON Cache)

Used for caching server responses and persisting lightweight user-facing data.

**Stored keys:**

| Key | Content | Format |
| --- | --- | --- |
| cached_offers | Last fetched list of all offers | JSON array (serialized List\<OfferModel\>) |
| cached_applicants_{offerId} | Applicant list per offer | JSON array (serialized List\<ApplicantModel\>) |
| cached_analytics_{endpoint} | Last analytics payload per BQ endpoint | JSON object |
| cached_offers_timestamp | When the offers cache was last updated | ISO 8601 string |
| pending_operations | Queue of unsynced write operations | JSON array of PendingOperation objects |
| user_preferences | Dark mode, language | JSON object |

**Cache invalidation policy:** Caches are refreshed on every successful network fetch. There is no TTL-based expiry — the app always prefers fresh server data when connected and falls back to cache only when offline.

### PendingOperation Model

```dart
class PendingOperation {
  final String id;         // UUID for deduplication
  final String method;     // "POST", "PUT", "DELETE", "PATCH"
  final String endpoint;   // e.g. "/offers", "/offers/123"
  final Map? body;
  final DateTime createdAt;
}
```

The queue is serialized as a JSON array and stored under pending_operations. The SyncService processes entries in FIFO order on connectivity restoration.

### Tier 2: flutter_secure_storage (Encrypted Key-Value)

Used exclusively for sensitive authentication data.

| Key | Content |
| --- | --- |
| jwt_access_token | Current JWT access token |
| jwt_refresh_token | Refresh token for silent re-authentication |
| token_expiry | Token expiration timestamp |

flutter_secure_storage uses Android Keystore (Android) and iOS Keychain (iOS), ensuring tokens are encrypted at rest and never accessible to other apps.

### CRUD Operations (Cache Layer)

```dart
// Save offers to cache
Future cacheOffers(List offers) async {
  final prefs = await SharedPreferences.getInstance();
  final json = jsonEncode(offers.map((o) => o.toJson()).toList());
  await prefs.setString('cached_offers', json);
  await prefs.setString('cached_offers_timestamp', DateTime.now().toIso8601String());
}

// Load offers from cache
Future<List?> getCachedOffers() async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('cached_offers');
  if (raw == null) return null;
  final list = jsonDecode(raw) as List;
  return list.map((e) => OfferModel.fromJson(e)).toList();
}

// Queue a pending operation
Future enqueuePendingOperation(PendingOperation op) async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString('pending_operations') ?? '[]';
  final queue = (jsonDecode(raw) as List)
      .map((e) => PendingOperation.fromJson(e))
      .toList();
  queue.add(op);
  await prefs.setString('pending_operations', jsonEncode(queue.map((e) => e.toJson()).toList()));
}
```

### Tier 3: Hive (BD Llave/Valor)

Used as a faster persistent alternative to SharedPreferences for analytics payloads. Hive stores data as binary key-value pairs on disk, with synchronous reads that avoid the async overhead of SharedPreferences.

| Box | Content | Format |
|---|---|---|
| analytics_box | Analytics payload per BQ endpoint | Map (binary) |
| analytics_ts_box | Timestamp per analytics endpoint | ISO 8601 string |

**Read flow:** LRU (RAM) → Hive (disk, synchronous) → SharedPreferences → Network

### Tier 4: sqflite — SQLite Relational Database

Used to persist search history from the Application Search screen. Allows offline access to recent searches and their results across app restarts.

**Table: search_history**

| Column | Type | Description |
|---|---|---|
| id | INTEGER PK | Auto-incremented row ID |
| query | TEXT | Search term entered by the user |
| results | TEXT | JSON-encoded list of ApplicationSearchModel |
| searched_at | TEXT | ISO 8601 timestamp of the search |

**Operations:**
- `saveSearch(query, resultsJson)` — INSERT on every successful backend search
- `findCachedQuery(query)` — SELECT to serve cached results when offline
- `getRecentSearches()` — SELECT last 10 searches for history UI
- `pruneOld()` — DELETE entries older than 7 days on app start


## Storage Summary

| Type | Technology | Purpose | Implemented By |
|---|---|---|---|
| JWT access + refresh token | flutter_secure_storage (Android Keystore) | Encrypted token persistence for biometric offline unlock; cleared on logout | Santiago Reyes |
| Offers list cache | SharedPreferences (JSON) | Offline offer browsing across restarts; restored by AppState on cold start | Santiago Reyes |
| Applications list cache | SharedPreferences (JSON) | Offline applications list across restarts; restored by AppState on cold start | Santiago Reyes |
| Analytics payload cache (BQ7) | SharedPreferences (JSON + timestamp) | Cache-first load for time-to-first-application screen; survives app restarts | Santiago Reyes |
| Pending operations queue | SharedPreferences (JSON array) | Offline write queue (POST/PATCH/PUT/DELETE); flushed by SyncService on reconnect | Santiago Reyes |
| User profile preferences | Backend (GET/PUT /users/me) + Provider | Dark mode and language persisted server-side; synced to UI on login and profile update | David Hernandez |
| Analytics payload cache (BQ3) | SharedPreferences (JSON + timestamp) | Cache-first load for acceptance rate dashboard; survives app restarts | David Hernandez |
| Analytics payload cache (BQ2) | SharedPreferences (JSON + timestamp) | Cache-first load for GPA per offer dashboard; serves stale data when offline | Guillermo Hernández |
| Analytics payload cache (Top Applicants) | SharedPreferences (JSON + timestamp) | Cache-first load for leaderboard screen; serves stale data when offline | Guillermo Hernández |
| Analytics payload cache (BQ10) | SharedPreferences (JSON + timestamp) | Cache-first load for applications-per-semester screen; survives app restarts | Guillermo Hernández |

---

## Kotlin — Student App

The Kotlin Student App uses a layered local storage approach. Each technology handles a different type of data.

### In-Memory Cache — OfferCache Singleton (Isabella Lozano)

Used for caching the offers list during an active session.

| Data | Storage | TTL |
| --- | --- | --- |
| Last fetched offers list | OfferCache (RAM) | 5 minutes |

The OfferCache Singleton stores a `List<OfferModel>` with a `lastFetchedAt` timestamp. If the age of the cache is less than 5 minutes, the repository returns it directly without a network call. After TTL expiry, the next load fetches fresh data and updates the cache. Cache is invalidated manually when the user triggers a forced refresh.

### Room Database — Application Cache (Nicolás Torres)

Every successful GET /applications response is saved to a Room database (`AppDatabase`). This allows `MyApplicationsScreen` to display the student's application history even without connectivity.

**Entity:** `ApplicationEntity` stores the full application record including offer details, GPA, status, and rating sub-scores. The `cachedAt` field records when the row was last written.

**DAO:** `ApplicationDao` exposes both reactive (`Flow<List<ApplicationEntity>>`) and one-shot (`suspend fun getAll()`) queries. The `getRatingBreakdown()` query computes the BQ3 averages directly in SQL:

```kotlin
@Query("""
    SELECT AVG(rating) as avgOverall, AVG(ratingPunctuality) as avgPunctuality,
           AVG(ratingQuality) as avgQuality, AVG(ratingAttitude) as avgAttitude,
           COUNT(*) as ratedCount
    FROM applications WHERE isCompleted = 1 AND rating IS NOT NULL
""")
suspend fun getRatingBreakdown(): RatingBreakdown?
```

New data is written with `OnConflictStrategy.REPLACE`, so the local cache always reflects the latest server state after a successful fetch.

### LRU Memory Cache — ApplicationsCache (Nicolás Torres)

A `LinkedHashMap`-based in-memory cache for individual application detail records, with a 20-item capacity and a 15-minute TTL. When the student opens a recently loaded application detail, the record is served from memory in microseconds without hitting Room or the network.

```kotlin
private val cache = object : LinkedHashMap<String, Pair<MyApplicationItemDto, Long>>(
    16, 0.75f, true  // accessOrder = true → LRU eviction
) {
    override fun removeEldestEntry(...) = size > 20
}
```

### DataStore Preferences — User Profile (Nicolás Torres)

Profile data (name, email, department, language, dark mode) is saved to DataStore on every successful load or edit. When the profile screen opens without connectivity, it reads from DataStore instead of showing an error. DataStore is preferred over SharedPreferences here because it is type-safe and supports `Flow` for reactive reads.

```kotlin
suspend fun saveUserPreferences(name: String, email: String, department: String,
                                 language: String, isDarkMode: Boolean) {
    context.dataStore.edit { prefs ->
        prefs[KEY_USER_NAME]  = name
        prefs[KEY_EMAIL]      = email
        prefs[KEY_DEPARTMENT] = department
        prefs[KEY_LANGUAGE]   = language
        prefs[KEY_DARK_MODE]  = isDarkMode
    }
}
```

### SharedPreferences — Calendar Queue & Auth Tokens (Isabella Lozano)

Used for persisting data that must survive app restarts.

| Key | Content | Format |
| --- | --- | --- |
| goatly_calendar_prefs / pending_calendar_events | Queue of calendar events pending insertion | JSON array of PendingCalendarEvent objects |
| goatly_calendar_prefs / synced_offer_ids | Set of offer IDs successfully added to calendar | StringSet |
| TokenManager keys | JWT access token | Encrypted String |

### PendingCalendarEvent Model

```kotlin
data class PendingCalendarEvent(
    val offerId: String,
    val title: String,
    val dateTimeMillis: Long,
    val durationHours: Int,
    val location: String
)
```

### CRUD Operations — Calendar Queue

```kotlin
fun enqueuePendingEvent(context: Context, event: PendingCalendarEvent) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val existing = getPendingEvents(context).toMutableList()
    existing.add(event)
    prefs.edit().putString(KEY_PENDING_EVENTS, serializeEvents(existing)).apply()
}

fun getPendingEvents(context: Context): List<PendingCalendarEvent> {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val json = prefs.getString(KEY_PENDING_EVENTS, null) ?: return emptyList()
    return deserializeEvents(json)
}

fun markAsSynced(context: Context, offerId: String) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val synced = prefs.getStringSet(KEY_SYNCED_OFFER_IDS, emptySet())?.toMutableSet() ?: mutableSetOf()
    synced.add(offerId)
    prefs.edit().putStringSet(KEY_SYNCED_OFFER_IDS, synced).apply()
}
```

### Storage Summary

| Type | Technology | Purpose | Implemented By |
| --- | --- | --- | --- |
| Offer list cache | OfferCache (RAM) | Fast offer browsing within session | Isabella Lozano |
| Application list cache | Room AppDatabase | Offline My Applications across restarts | Nicolás Torres |
| Application detail cache | ApplicationsCache (LRU, RAM) | Fast per-record access, 15-min TTL | Nicolás Torres |
| User profile | DataStore Preferences | Offline profile screen, reactive reads | Nicolás Torres |
| Calendar event queue | SharedPreferences (JSON) | Pending calendar inserts across restarts | Isabella Lozano |
| Synced offer tracking | SharedPreferences (StringSet) | BQ12 indicator persistence | Isabella Lozano |
| Auth token | SharedPreferences | JWT persistence for biometric re-auth | Isabella Lozano |
| Room offer cache | Room GoatlyDatabase | Persistent offer caching across restarts | Isabella Lozano |
| Auth token + biometric session | SharedPreferences (TokenManager) | JWT persistence for biometric re-auth; cleared on logout | Andrés Cárdenas |

---

# Caching Strategies

## Flutter — Staff App

The Flutter app implements a **cache-first read strategy** combined with a **background refresh pattern**. This ensures the UI is always responsive (no blocking spinners for cached data) while silently staying up to date when online.

### Cache-First Read Pattern

When any screen loads data, the following sequence is followed:

1. **Check local cache** (shared_preferences) — If valid cached data exists, render it immediately.
2. **Trigger background network refresh** — Fetch fresh data from the FastAPI backend asynchronously.
3. **Update UI on success** — Once the background fetch completes, the ViewModel emits the updated state and the UI re-renders.

```dart
Future<List> getOffers() async {
  final cached = await _cacheService.getCachedOffers();
  if (cached != null) {
    _refreshOffersInBackground();
    return cached;
  }
  final offers = await _apiService.fetchOffers();
  await _cacheService.cacheOffers(offers);
  return offers;
}

void _refreshOffersInBackground() {
  _apiService.fetchOffers().then((offers) async {
    await _cacheService.cacheOffers(offers);
    notifyListeners();
  }).catchError((_) {});
}
```

### Image Caching with cached_network_image

All profile photos and offer-related images use the cached_network_image package for automatic disk + memory caching.

```dart
CachedNetworkImage(
  imageUrl: offer.imageUrl ?? '',
  fit: BoxFit.cover,
  placeholder: (context, url) => const CircularProgressIndicator(),
  errorWidget: (context, url, error) => const Icon(Icons.business_center),
)
```

### Analytics Cache

Each analytics endpoint has its own cache key in shared_preferences. The cache is updated after every successful API call. Cached analytics are served with a "Última actualización: [timestamp]" label so staff can assess data freshness.

### Key Design Principles

1. **No periodic polling** — Refreshes are triggered by user navigation events only.
2. **Fire-and-forget background sync** — Background refreshes do not block the UI thread.
3. **Graceful degradation** — If both cache and network are unavailable, an empty-state screen with a retry button is shown.
4. **Force refresh** — A pull-to-refresh gesture bypasses the cache and forces a direct server fetch.


### In-Memory LRU Cache — Analytics (Guillermo Hernández)

A `LinkedHashMap`-based LRU cache with a capacity of 10 entries sits as the fastest tier in the analytics cache stack. On every `loadAnalytics()` call, the LRU is checked first — if the key exists, the entry is moved to the most-recently-used position and returned immediately without any disk I/O.

```dart
class LruCache<K, V> {
  final int capacity;
  final _map = LinkedHashMap<K, V>();

  V? get(K key) {
    if (!_map.containsKey(key)) return null;
    final value = _map.remove(key) as V;
    _map[key] = value; // move to MRU position
    return value;
  }

  void put(K key, V value) {
    if (_map.containsKey(key)) _map.remove(key);
    if (_map.length >= capacity) _map.remove(_map.keys.first); // evict LRU
    _map[key] = value;
  }
}
```

**Full cache stack for analytics (Guillermo's screens):**

| Layer | Technology | Latency | Persistence |
|---|---|---|---|
| 1 | LRU (LinkedHashMap, cap=10) | ~μs | Session only |
| 2 | Hive Box | ~ms | Across restarts |
| 3 | SharedPreferences | ~ms | Across restarts |
| 4 | FastAPI backend | ~s | Source of truth |



---

## Kotlin — Student App

The Kotlin app combines two caching strategies: a **network-first with in-memory fallback** for offers (Isabella Lozano), and a **three-layer cache** for applications (Nicolás Torres).

### In-Memory Cache — OfferCache Singleton (Isabella Lozano)

The cache-check sequence in `ApiOfferRepository.getAllSuspend()`:

1. Check `OfferCache.isValid()` — if the cache is fresh (< 5 min), return it immediately without a network call.
2. If stale or empty, fetch from the FastAPI backend via Retrofit.
3. On success, update the cache. On failure, return stale data if available, otherwise fall back to MockOfferRepository.

```kotlin
suspend fun getAllSuspend(): List<OfferModel> {
    if (OfferCache.isValid()) return OfferCache.get()
    return try {
        val offers = api.getAllOffers().map { ... }
        OfferCache.set(offers)
        offers
    } catch (e: Exception) {
        if (OfferCache.get().isNotEmpty()) OfferCache.get()
        else MockOfferRepository().getAll()
    }
}
```

### Three-Layer Cache — Applications (Nicolás Torres)

Application data flows through three layers, each faster but smaller than the one below it:

| Layer | Technology | Speed | TTL | Purpose |
| --- | --- | --- | --- | --- |
| 1 — Memory | LRU LinkedHashMap (20 items) | ~μs | 15 min | Fast access to recently viewed records |
| 2 — Database | Room AppDatabase | ~ms | Until next fetch | Full list persistence across restarts |
| 3 — Network | Retrofit + FastAPI | ~s | — | Source of truth |

On every load: check LRU → if miss, check Room → if miss, fetch network → save to Room and LRU. On network failure: serve from Room with an offline banner.

**OkHttp HTTP Cache** is additionally applied to the `bq/top-offers` endpoint with `Cache-Control: public, max-age=3600`, since that data changes infrequently and a one-hour staleness window is acceptable. All other endpoints bypass the HTTP cache.

```kotlin
private val cacheControlInterceptor = Interceptor { chain ->
    val response = chain.proceed(chain.request())
    if (chain.request().url.encodedPath.contains("bq/top-offers")) {
        response.newBuilder()
            .header("Cache-Control", "public, max-age=3600")
            .build()
    } else response
}
```

---

# Multi-Threading Strategies

## Flutter — Staff App

Flutter uses Dart's single-threaded event loop with async/await for concurrency. The app employs several patterns to keep the UI thread responsive while heavy I/O operations run asynchronously.

### Async/Await — All I/O Operations

```dart
Future<List> fetchOffers() async {
  final response = await _dio.get('/offers');
  return (response.data as List).map((e) => OfferModel.fromJson(e)).toList();
}

Future cacheOffers(List offers) async {
  final prefs = await SharedPreferences.getInstance();
  await prefs.setString('cached_offers', jsonEncode(offers.map((o) => o.toJson()).toList()));
}
```

### Fire-and-Forget Background Refresh

```dart
void _refreshOffersInBackground() {
  _apiService.fetchOffers().then((offers) {
    _cacheService.cacheOffers(offers);
    notifyListeners();
  }).catchError((_) {});
}
```

### Stream-Based Connectivity Monitoring

```dart
_connectivitySubscription = Connectivity().onConnectivityChanged.listen(
  (List results) {
    final isNowOnline = !results.contains(ConnectivityResult.none);
    if (!_wasOnline && isNowOnline) {
      _syncService.flushPendingOperations();
      notifyListeners();
    }
    _wasOnline = isNowOnline;
  }
);
```

### FutureBuilder / ChangeNotifier for Reactive UI

```dart
FutureBuilder<List>(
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

```dart
Future flushPendingOperations() async {
  final ops = await _cacheService.getPendingOperations();
  for (final op in ops) {
    try {
      await _apiService.execute(op);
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

The Kotlin app uses Kotlin Coroutines with `viewModelScope` for all asynchronous operations. Three concurrency patterns are combined across the student features.

### `withContext(Dispatchers.IO)` — Profile (Nicolás Torres)

All network and DataStore calls in `ProfileViewModel` are dispatched to `Dispatchers.IO` using `withContext`. The main thread never performs I/O.

```kotlin
fun loadProfile() {
    viewModelScope.launch {
        _isLoading.value = true
        try {
            val result = withContext(Dispatchers.IO) { api.getMe("Bearer $token") }
            _user.value = result
            withContext(Dispatchers.IO) { userPrefs.saveUserPreferences(...) }
        } catch (_: Exception) { ... }
        _isLoading.value = false
    }
}
```

`viewModelScope` is used instead of `GlobalScope` so coroutines are automatically cancelled when the user navigates away, preventing memory leaks.

### `async/await` Parallel — Applications + Top Offers (Nicolás Torres)

`ApplicationsViewModel.load()` fetches applications and top-offers data concurrently using two `async` coroutines inside a `coroutineScope`. Total elapsed time is `max(t_apps, t_topOffers)` instead of `t_apps + t_topOffers`. If either coroutine fails, structured concurrency ensures the other is cancelled automatically.

```kotlin
val (response, topOffersList) = coroutineScope {
    val appsDeferred      = async(Dispatchers.IO) { retryWithBackoff { api.getMyApplications(...) } }
    val topOffersDeferred = async(Dispatchers.IO) { api.getTopOffers() }
    Pair(appsDeferred.await(), topOffersDeferred.await())
}
```

Network calls use `retryWithBackoff` for resilience against transient failures (1 s → 2 s → 4 s, 3 attempts):

```kotlin
private suspend fun <T> retryWithBackoff(times: Int = 3, initialDelayMs: Long = 1000L,
                                          block: suspend () -> T): T {
    var lastException: Exception? = null
    repeat(times) { attempt ->
        try { return block() }
        catch (e: Exception) {
            lastException = e
            if (attempt < times - 1) delay(initialDelayMs * (1L shl attempt))
        }
    }
    throw lastException!!
}
```

### `Flow + debounce + flatMapLatest` — Reactive Search (Nicolás Torres)

The search bar in `MyApplicationsScreen` uses a reactive pipeline so rapid keystrokes do not trigger redundant filter passes. `flatMapLatest` cancels any in-progress filtering as soon as the query changes.

```kotlin
_searchQuery
    .debounce(500)
    .distinctUntilChanged()
    .flatMapLatest { query ->
        _uiState.map { state ->
            val apps = /* extract list from current state */
            if (query.isEmpty()) apps
            else apps.filter { it.offer.title.contains(query, ignoreCase = true) }
        }
    }
    .collect { _filteredApplications.value = it }
```

### `async/await` Parallel — Calendar Sync (Isabella Lozano)

When the student applies to an offer with the calendar toggle enabled, two coroutines run in parallel on `Dispatchers.IO`: one for the backend POST and one for the calendar insert.

### `async/await` Triple Parallel — BQ13 + Applications + Top Offers (Andrés Cárdenas)

`ApplicationsViewModel.load()` was extended to fetch three endpoints concurrently. The third coroutine fetches the BQ13 analytics endpoint in parallel with the other two, so total elapsed time is `max(t_apps, t_topOffers, t_avgSemester)`.

```kotlin
val (response, topOffersList, avgSemesterList) = coroutineScope {
    val appsDeferred         = async(Dispatchers.IO) { retryWithBackoff { api.getMyApplications(...) } }
    val topOffersDeferred    = async(Dispatchers.IO) { api.getTopOffers() }
    val avgSemesterDeferred  = async(Dispatchers.IO) { api.getAvgApplicationsPerSemester() }
    Triple(appsDeferred.await(), topOffersDeferred.await(), avgSemesterDeferred.await())
}
```

### `restoreSession` with `Dispatchers.IO` — Biometric Login (Andrés Cárdenas)

After a successful biometric authentication, `restoreSession()` dispatches the `GET /users/me` call to `Dispatchers.IO` inside a `viewModelScope.launch`. The `showApp()` call is placed inside the `onDone` callback, guaranteeing the UI navigates to the shell only after the user object is fully loaded — eliminating the race condition where the home screen would render with a null user.

```kotlin
authViewModel.restoreSession {
    if (authViewModel.user.value != null) {
        profileViewModel.loadProfile()
        showApp(startDestination = Routes.SHELL)
    } else {
        showApp(startDestination = Routes.LOGIN)
    }
}
```

```kotlin
val backendJob  = async(Dispatchers.IO) { RetrofitClient.api.applyToOffer("Bearer $token", request) }
val calendarJob = async(Dispatchers.IO) { if (addToCalendar) CalendarSyncManager.addOfferToCalendar(...) else false }
backendJob.await()
val calendarSuccess = calendarJob.await()
// Coroutine 3 — UI update on Main thread
withContext(Dispatchers.Main) {
    _state.value = _state.value.copy(
        hasApplied = true,
        isAddedToCalendar = addToCalendar && calendarSuccess,
        isCalendarPending = addToCalendar && !calendarSuccess
    )
    onSuccess()
}
```

### Threading Model Summary

| Pattern | Used In | Purpose | Implemented By |
| --- | --- | --- | --- |
| `withContext(Dispatchers.IO)` | ProfileViewModel | Non-blocking network + DataStore I/O | Nicolás Torres |
| `async/await` parallel | ApplicationsViewModel | Concurrent applications + top-offers fetch | Nicolás Torres |
| `retryWithBackoff` | ApplicationsViewModel | Resilient API calls with exponential delays | Nicolás Torres |
| `Flow debounce + flatMapLatest` | MyApplicationsScreen search | Cancel stale filter passes on rapid input | Nicolás Torres |
| `async/await` parallel | Calendar sync | Concurrent backend + calendar insert | Isabella Lozano |
| `viewModelScope.launch` | All ViewModels | Lifecycle-safe coroutine scope | Both |
| `Dispatchers.IO` | All network + storage calls | Off-main-thread I/O | Both |
| `StateFlow + collectAsState` | UI layer | Reactive, lifecycle-safe rendering | Both |
| `withContext(Dispatchers.Main)` | Calendar sync — UI update | State update on main thread after parallel IO coroutines | Isabella Lozano |
| `async/await` parallel (3 coroutines) | ApplicationsViewModel | Concurrent apps + top-offers + avg-semester fetch | Andrés Cárdenas |
| `restoreSession` on `Dispatchers.IO` | MainActivity / AuthViewModel | Non-blocking session restore after biometric auth | Andrés Cárdenas |

---

# Ethics Video

[Link to the Ethics Video](https://youtu.be/ABoXPAyAYhs)