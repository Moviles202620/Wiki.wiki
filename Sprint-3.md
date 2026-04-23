# Sprint 3

## Implemented Business Questions
> These BQs are **different** from the ones implemented in Sprint 2. Each team member implements one BQ for this sprint.
| # | Business Question | Type | Rationale | Implemented By | Platform |
| --- | --- | --- | --- | --- | --- |
| BQ7 | What is the average time (in days) between a job offer being published and receiving its first application? | Type 2 | This metric reveals how attractive and visible a job posting is to students. A long average response time may indicate low visibility or poor offer description quality. The system aggregates timestamps from the `offers` and `applications` tables to compute this per-offer metric, helping staff optimize how and when they publish opportunities. | Santiago Reyes | Flutter |
| BQ8 | Which academic programs (careers) have the highest offer-to-application conversion rate? | Type 2 | Understanding which programs are most actively engaging with available job offers allows staff to tailor future postings and target underrepresented groups. The system cross-references student career data in the `users` table with application records to compute conversion ratios per program, helping the institution understand engagement by academic discipline. |  | Flutter |
| BQ9 | What percentage of applicants per job offer have a GPA above 4.0? | Type 2 | This question complements BQ2 (average GPA) by surfacing the distribution of high-performing applicants per offer. It gives staff a sharper lens to assess the academic quality of their applicant pool and adjust offer requirements accordingly. Computed from the `applications` table filtered by GPA threshold and grouped by offer. | | Flutter |
| BQ10 | How many applications does each student submit on average per semester? | Type 2 | This engagement metric helps the institution understand student behavior on the platform. A very low average may indicate poor discoverability or lack of interest; a very high average may suggest students are applying indiscriminately. Derived from aggregating application counts in the `applications` table grouped by student and semester. |  | Flutter |
| BQ11 | What is the most common rejection reason for applications per job offer? | Type 2 | Identifying recurring rejection patterns helps staff understand whether offers attract the right profiles. It can also surface feedback opportunities for students. The system aggregates rejection reasons stored in application status change records, grouped by offer. |  | Flutter |
| BQ12 | Which of the student's applied offers have been added to their calendar? | Type 2 | This question surfaces which offers a student has actively saved to their personal calendar after applying, indicating higher engagement and intent. The answer is derived from local device state (CalendarSyncManager + SharedPreferences) and displayed directly in the OfferDetailScreen as a visual indicator, making it a real-time, student-facing metric. | Isabella Lozano | Kotlin |

---

## Implemented Features

### Flutter — Staff App
All features from Sprint 2 are carried forward. New Sprint 3 features are marked.

| # | Feature | Description |
| --- | --- | --- |
| a | Staff Login with Biometric Authentication | Secure login via institutional credentials (email + password) with optional biometric unlock using Flutter's `local_auth` package. |
| b | Job Offer Creation | Staff creates new job offers with title, description, requirements, deadline, salary, and GPS location. Published via `POST /offers` through the FastAPI backend. |
| c | Applicant List View per Offer | Staff views the list of students who applied to a specific offer, with name, career, semester, GPA, and status badge. |
| d | Applicant Filtering (GPA, Semester, Career) | Staff filters applicants dynamically per offer using multi-criteria filters. Queries are sent to the backend with optional query parameters. |
| e | Application Acceptance Rate Dashboard (BQ3) | Visual analytics dashboard showing acceptance/rejection/pending breakdown per offer using a progress-bar card layout. |
| f | GPA Analytics Dashboard (BQ2) | Per-offer GPA analytics: average, minimum, and maximum GPA of applicants, with color-coded cards (green ≥ 4.0, yellow 3.5–4.0, red < 3.5). |
| g | Offer Edit & Delete | Staff edits or deletes existing job offers via `PUT /offers/{id}` and `DELETE /offers/{id}`. Cascade deletion removes all associated applications. |
| h | Smart Offer Insights | Auto-computed KPIs: total offers, total applications, acceptance rate, most/least popular offer. Fetched via `GET /analytics/insights`. |
| i | Application Search | Full-text search across all offers simultaneously. Queries backend via `GET /applications/search?q=`. Results ordered by GPA descending. |
| j | Offer Deadline Tracker | Context-aware deadline classifier: "Abierta", "Cierra pronto", "Expirada" badges computed from current time vs. deadline. Offers auto-sorted by urgency. |
| k | Top Applicants Leaderboard | Ranked leaderboard of all applicants by GPA, deduplicated across offers. Gold/silver/bronze medals for top 3. Fetched via `GET /analytics/top-applicants`. |
| l | Push Alert Notifications | OS-level push notifications for application status changes and new offer publications using `flutter_local_notifications`. |
| m | Student Rating After Job Completion | 5-star rating system with sub-categories (Puntualidad, Calidad del trabajo, Actitud). Persisted locally and synced via `PATCH /applications/{id}/status`. |
| n | User Profile & Theme Adaptation | Staff manages profile and preferences (dark mode, language) via `GET/PUT /users/me`. UI adapts in real time. |
| o | **[NEW S3]** Offline Offer Browsing with Local Cache | Offers previously fetched are persisted locally using `shared_preferences` + JSON serialization. If the network is unavailable, the staff app displays the last known list of offers with a subtle offline indicator banner. |
| p | **[NEW S3]** BQ7 — Time-to-First-Application Dashboard | New analytics screen showing, per offer, the average number of days between publication and the first application received. Data served by `GET /analytics/time-to-first-application`. |
| q | **[NEW S3]** BQ8 — Career Conversion Rate Dashboard | New analytics screen showing offer-to-application conversion rates by academic program. Data served by `GET /analytics/career-conversion-rate`. |
| r | **[NEW S3]** BQ9 — High-GPA Applicant Percentage per Offer | New analytics card integrated into the GPA dashboard showing the percentage of applicants with GPA ≥ 4.0 per offer. Data served by `GET /analytics/high-gpa-percentage`. |
| s | **[NEW S3]** BQ10 — Applications per Student per Semester | New analytics screen showing average application volume per student grouped by semester. Data served by `GET /analytics/applications-per-student`. |
| t | **[NEW S3]** BQ11 — Most Common Rejection Reason per Offer | New analytics screen surfacing the most frequent rejection reason per offer. Computed from the backend rejection reason field. |

### Kotlin — Student App
All features from Sprint 2 are carried forward. New Sprint 3 features are marked.

| # | Feature | Description |
| --- | --- | --- |
| a | Student Login with JWT Authentication | Login flow with email/password validation. Email must follow the @uniandes.edu.co format. Button is disabled when fields are empty. JWT token is stored in memory via the TokenManager Singleton and persisted in SharedPreferences for biometric re-authentication. Staff accounts are blocked with a redirect message. |
| b | Student Registration with Career Dropdown | Full registration flow with role selector (student/staff), dropdown with all 42 official Uniandes undergraduate programs, and real-time red error validation per field. Staff registration redirects the user with an informational message. |
| c | Job Offer Listing with Dynamic Filters | Offers are fetched from the public GET /offers endpoint and displayed in a card list. Category filters are generated dynamically from backend data. A bottom sheet allows filtering by distance (500m / 1km / 2km / 5km), toggling remote offers, and sorting by closest/farthest using Haversine distance calculation. |
| d | Offer Detail with OSMDroid Map and GPS | Full offer detail screen with OSMDroid map showing the offer location and the student's real-time position. Continuous GPS tracking via requestLocationUpdates (every 3s, minimum 5m displacement). Haversine-based distance calculation shown below the map. |
| e | Apply to Offer with Application Form | Students apply to offers through a dialog with fields for name, career, semester (1–12), GPA (0.0–5.0), availability dropdown (flexible/fixed/part-time), and motivation letter. All fields are validated in real time with red error messages. |
| f | Biometric Authentication | Returning students are prompted with BiometricPrompt on app launch if a valid JWT is stored. On success, the session is restored without requiring email/password re-entry. |
| g | View My Applications with Status Breakdown | Students can access a dedicated "My Applications" screen to view all submitted applications across all job offers. Applications are organized by status: pending review, accepted, rejected, or under review. A summary card at the top displays counts for each status, giving students a quick overview of their application portfolio at a glance. Tapping an application shows details including the job title, employer, submission date, current status, and any feedback from staff. This helps students track their application progress and engagement with the platform. |
| h | Password Change | Students can change their password from the profile settings. A dialog prompts for the current password (for verification) and then the new password, which must satisfy all password strength rules (8+ characters, one uppercase, one lowercase, one digit, one special character, no spaces or emojis). On successful submission, the new password is sent to the backend via `PUT /users/me` and a confirmation message ("Password updated successfully") is displayed. |
| i | **[NEW S3]** Password Strength Indicator | Real-time password strength checklist displayed below the password field in the RegisterScreen. Each rule is shown in red when not met and green when satisfied. Rules: at least 8 characters, one uppercase letter, one lowercase letter, one number, one special character, no spaces, no emojis. The register button is only enabled when all rules pass. |
| j | **[NEW S3]** Calendar Synchronization with Offline Queue | When applying to an offer, the student can toggle "Agregar al calendario" in the application dialog. If enabled, the app runs two parallel coroutines (async/await): one sends the POST /applications request to the backend, and the other inserts a native calendar event via the Android Calendar API (CalendarContract). If no calendar is available or the device is offline, the event is serialized to JSON and stored in a SharedPreferences queue (pending_calendar_events). When connectivity is restored, CalendarSyncManager.syncPendingEvents() flushes the queue automatically. The OfferDetailScreen shows a green banner ("Agregado a tu calendario") if the event was inserted successfully, or a yellow banner ("Sincronización pendiente") if it is queued. |
| k | **[NEW S3]** In-Memory Offer Cache | The OfferCache Singleton stores the last successful GET /offers response in memory with a 5-minute TTL. On subsequent loads within the TTL window, offers are served from memory without a network call. If the network fails and the TTL has expired, the last known cached list is served as a stale fallback. Only if the cache is completely empty does the app fall back to the MockOfferRepository. |
| l | **[NEW S3]** BQ12 — Calendar Adoption Indicator | Answers the business question: "Which of the student's applied offers have been added to their calendar?" Displayed in OfferDetailScreen as a visual badge: green if the offer was successfully added to the calendar, yellow if sync is pending. State is persisted in SharedPreferences via CalendarSyncManager and loaded on every screen open. |
| m | **[NEW S3]** My Applications with Offline Support and Real-Time Search | Student applications are automatically persisted in a local Room database each time they are fetched from the backend. If network connectivity is lost, the app displays the cached applications with an offline banner ("Offline Mode — Showing Saved Data"). When the connection is restored, the list syncs automatically via `GET /applications`. Additionally, a real-time search field allows students to filter applications by job title, company, or status using a reactive Flow pipeline with 300ms debounce. This provides instant, responsive search without repeated API calls, even when offline. |
| n | **[NEW S3]** Student Profile with Local Persistence | Student profile data (name, email, academic program, semester, GPA, language preference, and notification settings) is automatically persisted in DataStore each time it is successfully loaded from the backend or edited locally. If the student opens the profile screen without internet, locally cached data is displayed instead of an error. Profile edits (name, preferences, language) are sent to the backend via `PUT /users/me`; if offline, changes are applied optimistically in the UI and enqueued for sync upon reconnection. DataStore provides efficient, typed key-value persistence without the overhead of a relational database, ensuring fast profile loads even with large datasets. |

---

## Eventual Connectivity Strategies

### Flutter — Staff App
The Flutter Staff App is designed with an **offline-aware architecture**. Since this is a staff-facing tool (professors and administrators), the most critical connectivity scenario is being able to browse existing data (offers, applicant lists, analytics) even when temporarily offline. Write operations (creating/editing offers, changing application status) are queued and synced once connectivity is restored.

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

### Connectivity Scenarios — Flutter Staff App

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

### Kotlin — Student App
The Kotlin Student App is designed with an offline-aware architecture focused on the student's core flows: browsing offers, applying, viewing applications, managing profile, and calendar synchronization. Read operations (offer listing, applications view, profile) use a local-first strategy with Room database and DataStore. Write operations (calendar events, profile edits) are queued locally and synced when connectivity is restored.

| Feature | Connectivity Scenario | Strategy |
| --- | --- | --- |
| Student Login | Student tries to log in offline | **Requires network**: POST /auth/login requires connectivity. If the call fails, a red error message is shown. No offline fallback for first login. |
| Session Restore (Biometric) | Returning student opens app offline | **Token-based offline unlock**: JWT is stored in SharedPreferences. If a valid token exists and biometric auth succeeds, the session is restored without a network call. |
| Offer Listing | Student opens home screen offline | **In-memory cache fallback**: OfferCache Singleton serves the last known list if the network call fails. If the cache is empty, MockOfferRepository provides placeholder data. |
| Apply to Offer | Student applies while offline | **Requires network**: POST /applications requires connectivity. If the call fails, an error message is shown. The application is not queued locally. |
| Calendar Sync | Student applies with calendar toggle enabled, device offline or no calendar found | **Offline queue**: The calendar event is serialized to JSON and stored in SharedPreferences under pending_calendar_events. CalendarSyncManager.syncPendingEvents() is called when the app detects connectivity restoration via ConnectivityManager. |
| Offer Detail | Student opens detail screen offline | **Cache-first**: Offer data is served from OfferCache if available. The screen renders normally with cached data. |
| View My Applications | Student opens My Applications screen offline | **Room database cache**: Applications are persisted in local Room database. On offline, cached applications are displayed with an offline banner. When connectivity resumes, fresh data is synced via GET /applications and the UI updates. |
| Search Applications | Student searches applications while offline | **In-memory Flow**: Search operates on cached data stored in Room database using reactive Flow pipeline with debounce. Searches execute instantly without network calls, even when offline. |
| Student Profile | Student opens profile screen offline | **DataStore fallback**: Profile data persisted in DataStore is displayed immediately. No network call is required to view cached profile data. |
| Edit Profile | Student edits profile while offline | **Optimistic local update**: Profile changes are applied immediately to DataStore and UI. Edit request is queued for sync. When connectivity is restored, PUT /users/me is sent with pending changes. |

### Connectivity Scenarios — Kotlin Student App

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

| Scenario Name | Student opens My Applications screen offline |
| --- | --- |
| **Quality Attributes** | Availability, resilience, data persistence |
| **App Status & Context** | The student taps "My Applications" while the device is offline. Previously fetched applications exist in the Room database. |
| **Systemic Reaction** | The app loads applications from Room database without making a network call. An offline banner ("Offline Mode — Showing Saved Data") is displayed at the top. The application list is fully functional: student can view application details, search with the reactive Flow pipeline, and see status breakdowns. When connectivity is restored, fresh data is fetched via GET /applications and merged with local data. |

| Scenario Name | Student searches applications while offline |
| --- | --- |
| **Quality Attributes** | Responsiveness, resilience |
| **App Status & Context** | The student is viewing My Applications offline and types in the search field to filter by job title or status. |
| **Systemic Reaction** | The reactive Flow pipeline in the ViewModel debounces input (300ms) and filters the Room database results in real time. Search results appear instantly without network calls. All filtering logic operates on locally cached data. |

| Scenario Name | Student edits profile while offline |
| --- | --- |
| **Quality Attributes** | Eventual connectivity, optimistic UI, data durability |
| **App Status & Context** | The student edits their profile (language preference, notification settings) while offline. |
| **Systemic Reaction** | Changes are applied immediately to DataStore and reflected in the UI. A local sync flag is set. When connectivity is restored, the pending PUT /users/me request is sent with all accumulated changes. The profile screen shows a brief sync-in-progress indicator, then a confirmation message. |

---

## Local Storage Strategies

### Flutter — Staff App

| Tier | Technology | Key | Content | Format |
| --- | --- | --- | --- | --- |
| 1 | `shared_preferences` | `cached_offers` | Last fetched list of all offers | JSON array (serialized `List<OfferModel>`) |
| 1 | `shared_preferences` | `cached_applicants_{offerId}` | Applicant list per offer | JSON array (serialized `List<ApplicantModel>`) |
| 1 | `shared_preferences` | `cached_analytics_{endpoint}` | Last analytics payload per BQ endpoint | JSON object |
| 1 | `shared_preferences` | `cached_offers_timestamp` | When the offers cache was last updated | ISO 8601 string |
| 1 | `shared_preferences` | `pending_operations` | Queue of unsynced write operations | JSON array of `PendingOperation` objects |
| 1 | `shared_preferences` | `user_preferences` | Dark mode, language | JSON object |
| 2 | `flutter_secure_storage` | `jwt_access_token` | Current JWT access token | Encrypted string |
| 2 | `flutter_secure_storage` | `jwt_refresh_token` | Refresh token for silent re-authentication | Encrypted string |
| 2 | `flutter_secure_storage` | `token_expiry` | Token expiration timestamp | Encrypted string |

**Cache invalidation policy:** Caches are refreshed on every successful network fetch. There is no TTL-based expiry — the app always prefers fresh server data when connected and falls back to cache only when offline.

### Kotlin — Student App

| Tier | Technology | Key/Table | Content | Format |
| --- | --- | --- | --- | --- |
| 1 | OfferCache (RAM) | N/A | Last fetched offers list | `List<OfferModel>` with `lastFetchedAt` timestamp (5 min TTL) |
| 2 | Room Database | `ApplicationEntity` table | Student applications for offline access and search | SQLite with `id`, `offerId`, `jobTitle`, `company`, `status`, `submissionDate`, `details` |
| 2 | Room Database | `ApplicationDao` methods | Reactive queries for applications | Flow<List<ApplicationEntity>> with full-text search support |
| 3 | DataStore | `student_name` | Student's full name | String |
| 3 | DataStore | `student_email` | Student's institutional email | String |
| 3 | DataStore | `student_program` | Academic program / career | String |
| 3 | DataStore | `student_semester` | Current semester (1–12) | Int |
| 3 | DataStore | `student_gpa` | Current GPA | Float |
| 3 | DataStore | `language_preference` | UI language (es/en) | String |
| 3 | DataStore | `notifications_enabled` | Notification opt-in | Boolean |
| 3 | DataStore | `pending_profile_edits` | Queued profile changes for offline sync | JSON String |
| 4 | SharedPreferences | `goatly_calendar_prefs / pending_calendar_events` | Queue of calendar events pending insertion | JSON array of `PendingCalendarEvent` objects |
| 4 | SharedPreferences | `goatly_calendar_prefs / synced_offer_ids` | Set of offer IDs successfully added to calendar | StringSet |

---

## Caching Strategies

### Flutter — Staff App

| Strategy | Implementation | Pattern | Purpose |
| --- | --- | --- | --- |
| Cache-First Read | Check local cache → Trigger background refresh → Update UI on success | Async/await with fire-and-forget | UI always responsive; silent background updates |
| Image Caching | `cached_network_image` package | Automatic disk + memory caching | Fast image loads; reduced bandwidth |
| Analytics Cache | Per-endpoint cache key in `shared_preferences` | Cache on every successful API call | Offline dashboard rendering with freshness timestamps |
| No Periodic Polling | User navigation events only | Event-driven refresh | Efficient, on-demand data updates |
| Pull-to-Refresh | Gesture-based force refresh | Bypass cache strategy | User-initiated fresh data fetch |
| Graceful Degradation | Empty-state + retry button | Cache + network both unavailable | No crashes; clear user guidance |

### Kotlin — Student App

| Tier | Technology | TTL | Cache Strategy | Purpose |
| --- | --- | --- | --- | --- |
| **In-Memory (Session)** | OfferCache Singleton | 5 min | Fresh: direct return; Stale/Empty: fetch from network; Network fail: stale fallback; No cache: mock fallback | Fast offer browsing within session with 4-level fallback |
| **Persistent (Offline)** | Room Database | ∞ | Insert on network fetch; Query from Room on load; Full-text search with Flow | Applications with search; survives app restart |
| **Preference** | DataStore (Proto) | ∞ | Read from DataStore on load; Update immediately on edit; Sync changes on reconnection | Profile data with type safety and instant loads |

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| **Read-first from local** | Room and DataStore checked before network calls | Avoid unnecessary network requests |
| **Reactive UI** | Flow observables | Automatic UI updates when cached data changes |
| **Background sync** | Network fetches update local storage asynchronously | Non-blocking UI thread |
| **Debounced search** | Flow with 300ms debounce | Prevent excessive database queries during rapid typing |
| **Graceful offline** | Cached data with offline indicator | Continue functionality without network |

---

## Multi-Threading Strategies

### Flutter — Staff App

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| **Async/Await** | All API calls, cache reads/writes | Non-blocking I/O |
| **Fire-and-Forget** | Background cache refresh | UI-responsive silent data refresh |
| **Streams** | Connectivity monitoring | Real-time network state detection |
| **FutureBuilder / Consumer** | UI layer | Reactive, lifecycle-safe rendering |
| **Sequential async loop** | Pending-operations sync | FIFO queue flush without race conditions |

### Kotlin — Student App

| Pattern | Implementation | Purpose |
| --- | --- | --- |
| **async/await parallel** | Calendar sync + backend apply | Non-blocking concurrent I/O |
| **Flow with debounce** | Application search | Responsive, non-blocking filtering |
| **viewModelScope.launch** | All ViewModel operations | Lifecycle-safe coroutine scope |
| **Dispatchers.IO** | Network calls, Room, DataStore | Off-main-thread I/O |
| **Dispatchers.Main** | UI updates, state changes | Main-thread-only operations |
| **StateFlow + collectAsState** | UI layer | Reactive, lifecycle-safe rendering |
| **Structured concurrency** | Coroutines inside viewModelScope | Automatic cancellation on ViewModel clear |