<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 3</h1>
<h1>Implemented Business Questions</h1>
<blockquote>
<p>These BQs are <strong>different</strong> from the ones implemented in Sprint 2. Each team member implements one BQ for this sprint.
hese BQs are **different** from the ones implemented in Sprint 2. Each team member implements one BQ for this sprint.
| # | Business Question | Type | Rationale | Implemented By | Platform |
| --- | --- | --- | --- | --- | --- |
| BQ7 | What is the average time (in days) between a job offer being published and receiving its first application? | Type 2 | This metric reveals how attractive and visible a job posting is to students. A long average response time may indicate low visibility or poor offer description quality. The system aggregates timestamps from the offers and applications tables to compute this per-offer metric, helping staff optimize how and when they publish opportunities. | Santiago Reyes | Flutter |
| BQ8 | Which academic programs (careers) have the highest offer-to-application conversion rate? | Type 2 | Understanding which programs are most actively engaging with available job offers allows staff to tailor future postings and target underrepresented groups. The system cross-references student career data in the users table with application records to compute conversion ratios per program, helping the institution understand engagement by academic discipline. |  | Flutter |
| BQ9 | What percentage of applicants per job offer have a GPA above 4.0? | Type 2 | This question complements BQ2 (average GPA) by surfacing the distribution of high-performing applicants per offer. It gives staff a sharper lens to assess the academic quality of their applicant pool and adjust offer requirements accordingly. Computed from the applications table filtered by GPA threshold and grouped by offer. | | Flutter |
| BQ10 | How many applications does each student submit on average per semester? | Type 2 | This engagement metric helps the institution understand student behavior on the platform. A very low average may indicate poor discoverability or lack of interest; a very high average may suggest students are applying indiscriminately. Derived from aggregating application counts in the applications table grouped by student and semester. |  | Flutter |
| BQ11 | What is the most common rejection reason for applications per job offer? | Type 2 | Identifying recurring rejection patterns helps staff understand whether offers attract the right profiles. It can also surface feedback opportunities for students. The system aggregates rejection reasons stored in application status change records, grouped by offer. |  | Flutter |
| BQ12 | Which of the student's applied offers have been added to their calendar? | Type 2 | This question surfaces which offers a student has actively saved to their personal calendar after applying, indicating higher engagement and intent. The answer is derived from local device state (CalendarSyncManager + SharedPreferences) and displayed directly in the OfferDetailScreen as a visual indicator, making it a real-time, student-facing metric. | Isabella Lozano | Kotlin |
| BQ3 | What is the student's average performance rating broken down by evaluation dimension (overall, punctuality, quality, attitude)? | Type 2 | This question allows students to understand in which performance dimension they excel or need improvement. Computed entirely from the local Room database (completed applications with ratings), making it available offline. Displayed as a color-coded card in MyApplicationsScreen. | Nicolás Torres | Kotlin |
</p>
</blockquote>
<hr>
<h1>Implemented Features</h1>
<h2>Flutter — Staff App</h2>
<p>All features from Sprint 2 are carried forward. New Sprint 3 features are marked.</p>
<h3>a. Staff Login with Biometric Authentication</h3>
<p>Secure login via institutional credentials (email + password) with optional biometric unlock using Flutter's local_auth package.</p>
<h3>b. Job Offer Creation</h3>
<p>Staff creates new job offers with title, description, requirements, deadline, salary, and GPS location. Published via POST /offers through the FastAPI backend.</p>
<h3>c. Applicant List View per Offer</h3>
<p>Staff views the list of students who applied to a specific offer, with name, career, semester, GPA, and status badge.</p>
<h3>d. Applicant Filtering (GPA, Semester, Career)</h3>
<p>Staff filters applicants dynamically per offer using multi-criteria filters. Queries are sent to the backend with optional query parameters.</p>
<h3>e. Application Acceptance Rate Dashboard (BQ3)</h3>
<p>Visual analytics dashboard showing acceptance/rejection/pending breakdown per offer using a progress-bar card layout.</p>
<h3>f. GPA Analytics Dashboard (BQ2)</h3>
<p>Per-offer GPA analytics: average, minimum, and maximum GPA of applicants, with color-coded cards (green ≥ 4.0, yellow 3.5–4.0, red &lt; 3.5).</p>
<h3>g. Offer Edit &amp; Delete</h3>
<p>Staff edits or deletes existing job offers via PUT /offers/{id} and DELETE /offers/{id}. Cascade deletion removes all associated applications.</p>
<h3>h. Smart Offer Insights</h3>
<p>Auto-computed KPIs: total offers, total applications, acceptance rate, most/least popular offer. Fetched via GET /analytics/insights.</p>
<h3>i. Application Search</h3>
<p>Full-text search across all offers simultaneously. Queries backend via GET /applications/search?q=. Results ordered by GPA descending.</p>
<h3>j. Offer Deadline Tracker</h3>
<p>Context-aware deadline classifier: "Abierta", "Cierra pronto", "Expirada" badges computed from current time vs. deadline. Offers auto-sorted by urgency.</p>
<h3>k. Top Applicants Leaderboard</h3>
<p>Ranked leaderboard of all applicants by GPA, deduplicated across offers. Gold/silver/bronze medals for top 3. Fetched via GET /analytics/top-applicants.</p>
<h3>l. Push Alert Notifications</h3>
<p>OS-level push notifications for application status changes and new offer publications using flutter_local_notifications.</p>
<h3>m. Student Rating After Job Completion</h3>
<p>5-star rating system with sub-categories (Puntualidad, Calidad del trabajo, Actitud). Persisted locally and synced via PATCH /applications/{id}/status.</p>
<h3>n. User Profile &amp; Theme Adaptation</h3>
<p>Staff manages profile and preferences (dark mode, language) via GET/PUT /users/me. UI adapts in real time.</p>
<h3>o. <strong>[NEW S3]</strong> Offline Offer Browsing with Local Cache</h3>
<p>Offers previously fetched are persisted locally using shared_preferences + JSON serialization. If the network is unavailable, the staff app displays the last known list of offers with a subtle offline indicator banner.</p>
<h3>p. <strong>[NEW S3]</strong> BQ7 — Time-to-First-Application Dashboard</h3>
<p>New analytics screen showing, per offer, the average number of days between publication and the first application received. Data served by GET /analytics/time-to-first-application.</p>
<h3>q. <strong>[NEW S3]</strong> BQ8 — Career Conversion Rate Dashboard</h3>
<p>New analytics screen showing offer-to-application conversion rates by academic program. Data served by GET /analytics/career-conversion-rate.</p>
<h3>r. <strong>[NEW S3]</strong> BQ9 — High-GPA Applicant Percentage per Offer</h3>
<p>New analytics card integrated into the GPA dashboard showing the percentage of applicants with GPA ≥ 4.0 per offer. Data served by GET /analytics/high-gpa-percentage.</p>
<h3>s. <strong>[NEW S3]</strong> BQ10 — Applications per Student per Semester</h3>
<p>New analytics screen showing average application volume per student grouped by semester. Data served by GET /analytics/applications-per-student.</p>
<h3>t. <strong>[NEW S3]</strong> BQ11 — Most Common Rejection Reason per Offer</h3>
<p>New analytics screen surfacing the most frequent rejection reason per offer. Computed from the backend rejection reason field.</p>
<hr>
<h2>Kotlin — Student App</h2>
<p>All features from Sprint 2 are carried forward. New Sprint 3 features are marked.</p>
<h3>a. Student Login with JWT Authentication</h3>
<p>Login flow with email/password validation. Email must follow the @uniandes.edu.co format. Button is disabled when fields are empty. JWT token is stored in memory via the TokenManager Singleton and persisted in SharedPreferences for biometric re-authentication. Staff accounts are blocked with a redirect message.</p>
<h3>b. Student Registration with Career Dropdown</h3>
<p>Full registration flow with role selector (student/staff), dropdown with all 42 official Uniandes undergraduate programs, and real-time red error validation per field. Staff registration redirects the user with an informational message.</p>
<h3>c. Job Offer Listing with Dynamic Filters</h3>
<p>Offers are fetched from the public GET /offers endpoint and displayed in a card list. Category filters are generated dynamically from backend data. A bottom sheet allows filtering by distance (500m / 1km / 2km / 5km), toggling remote offers, and sorting by closest/farthest using Haversine distance calculation.</p>
<h3>d. Offer Detail with OSMDroid Map and GPS</h3>
<p>Full offer detail screen with OSMDroid map showing the offer location and the student's real-time position. Continuous GPS tracking via requestLocationUpdates (every 3s, minimum 5m displacement). Haversine-based distance calculation shown below the map.</p>
<h3>e. Apply to Offer with Application Form</h3>
<p>Students apply to offers through a dialog with fields for name, career, semester (1–12), GPA (0.0–5.0), availability dropdown (flexible/fixed/part-time), and motivation letter. All fields are validated in real time with red error messages.</p>
<h3>f. Biometric Authentication</h3>
<p>Returning students are prompted with BiometricPrompt on app launch if a valid JWT is stored. On success, the session is restored without requiring email/password re-entry.</p>
<h3>g. My Applications with Status Overview</h3>
<p>Students can view all their submitted applications in a dedicated screen. Each application card displays the offer title, current status (pending/accepted/rejected/completed), and submission date. A summary header shows the count of applications in each status category, giving students a quick overview of their engagement with the platform. Applications can be filtered by status via a tab selector.</p>
<h3>h. Edit Profile</h3>
<p>Students can edit their personal information (name, department, language preference, dark mode) from the profile screen. Changes are validated and submitted via PUT /users/me. On success, the updated data is immediately persisted to DataStore so it is available offline on subsequent visits.</p>
<h3>i. Change Password</h3>
<p>Students can change their account password from the profile screen through a dedicated form with current password, new password, and confirmation fields. The new password is validated against strength rules before submission. The request is processed via PATCH /users/me/password on Dispatchers.IO to avoid blocking the main thread.</p>
<h3>j. <strong>[NEW S3]</strong> Password Strength Indicator</h3>
<p>Real-time password strength checklist displayed below the password field in the RegisterScreen. Each rule is shown in red when not met and green when satisfied. Rules: at least 8 characters, one uppercase letter, one lowercase letter, one number, one special character, no spaces, no emojis. The register button is only enabled when all rules pass.</p>
<h3>k. <strong>[NEW S3]</strong> Calendar Synchronization with Offline Queue</h3>
<p>When applying to an offer, the student can toggle "Agregar al calendario" in the application dialog. If enabled, the app runs two parallel coroutines (async/await): one sends the POST /applications request to the backend, and the other inserts a native calendar event via the Android Calendar API (CalendarContract). If no calendar is available or the device is offline, the event is serialized to JSON and stored in a SharedPreferences queue (pending_calendar_events). When connectivity is restored, CalendarSyncManager.syncPendingEvents() flushes the queue automatically. The OfferDetailScreen shows a green banner ("Agregado a tu calendario") if the event was inserted successfully, or a yellow banner ("Sincronización pendiente") if it is queued.</p>
<h3>l. <strong>[NEW S3]</strong> In-Memory Offer Cache</h3>
<p>The OfferCache Singleton stores the last successful GET /offers response in memory with a 5-minute TTL. On subsequent loads within the TTL window, offers are served from memory without a network call. If the network fails and the TTL has expired, the last known cached list is served as a stale fallback. Only if the cache is completely empty does the app fall back to the MockOfferRepository.</p>
<h3>m. <strong>[NEW S3]</strong> BQ12 — Calendar Adoption Indicator</h3>
<p>Answers the business question: "Which of the student's applied offers have been added to their calendar?" Displayed in OfferDetailScreen as a visual badge: green if the offer was successfully added to the calendar, yellow if sync is pending. State is persisted in SharedPreferences via CalendarSyncManager and loaded on every screen open.</p>
<h3>n. <strong>[NEW S3]</strong> My Applications with Offline Support and Reactive Search</h3>
<p>The My Applications screen persists all student applications locally in a Room database every time they are fetched from the backend. If connectivity is lost, the app displays the last saved data with an offline banner instead of showing an error. When the network is restored, data is automatically re-fetched and the local database is updated. Additionally, a search bar filters applications in real time using a reactive pipeline built with Flow and debounce, cancelling stale queries with flatMapLatest when the user types a new character before the previous filter completes.</p>
<h3>o. <strong>[NEW S3]</strong> Student Profile with Local Persistence</h3>
<p>Student profile data (name, department, language, preferences) is saved to DataStore every time it is successfully loaded or edited. If the student opens the profile screen without a network connection, the locally persisted data is displayed instead of an error state, ensuring a seamless experience regardless of connectivity.</p>
<h3>p. <strong>[NEW S3]</strong> BQ3 — Student Performance Rating Breakdown</h3>
<p>Answers the business question: "What is the student's average performance rating broken down by evaluation dimension?" A "MY PERFORMANCE" card is shown in MyApplicationsScreen when the student has at least one completed and rated application. The card displays four color-coded averages (overall, punctuality, quality, attitude) computed entirely from the local Room database via a SQL aggregate query, making it available even when offline.</p>
<hr>
<h1>Eventual Connectivity Strategies</h1>
<h2>Flutter — Staff App</h2>
<p>The Flutter Staff App is designed with an <strong>offline-aware architecture</strong>. Since this is a staff-facing tool (professors and administrators), the most critical connectivity scenario is being able to browse existing data (offers, applicant lists, analytics) even when temporarily offline. Write operations (creating/editing offers, changing application status) are queued and synced once connectivity is restored.
The table below summarizes the connectivity strategy per feature:</p>

Feature | Connectivity Scenario | Strategy
-- | -- | --
a. Staff Login | User tries to log in offline | Requires network: JWT auth calls the FastAPI backend. If no internet, a SnackBar informs the user. No offline fallback for first login.
b. Biometric Login | Returning user opens app offline | Token-based offline unlock: The JWT access token is stored in memory; the refresh token is persisted securely via flutter_secure_storage. If a valid non-expired token exists and biometric auth succeeds, the user is admitted without a network call.
c. Offer Listing | Staff opens the offers screen offline | Cache-first: Offers are persisted locally via shared_preferences (JSON-encoded list) after every successful network fetch. On load, the app checks connectivity: if offline, it reads from the local cache and shows an offline banner.
d. Offer Creation | Staff creates an offer while offline | Queued write: The new offer payload is serialized and stored in a local pending-operations queue (JSON in shared_preferences). A ConnectivityService listener detects network restoration and flushes the queue automatically via POST /offers.
e. Offer Edit & Delete | Staff edits/deletes while offline | Queued write: Same pending-operations queue strategy. The operation type (PUT/DELETE), offer ID, and payload are stored. Queue is flushed on reconnection.
f. Applicant List View | Staff views applicants offline | Cache-first per offer: Applicant lists are cached locally keyed by offer ID after first load. Offline access returns the cached list with a stale-data notice.
g. Application Status Update (Accept/Reject) | Staff changes status offline | Queued write: Status change is stored locally with a pending flag. The student's local record is updated optimistically. Sync occurs when connectivity resumes.
h. Analytics Dashboards (BQ2, BQ3, BQ7–BQ11) | Staff opens analytics while offline | Cache-first: Last analytics payload per endpoint is cached in shared_preferences. If offline, cached data is rendered with a timestamp label ("Last updated: X"). If no cache exists, an empty-state screen prompts the user to reconnect.
i. Push Notifications | Device loses connectivity mid-session | Handled by OS: flutter_local_notifications dispatches local (device-side) notifications without a network. Remote push notifications (server-triggered) are queued by the FCM infrastructure and delivered when connectivity is restored.
j. Profile & Preferences | Staff edits preferences offline | Optimistic local update: Changes are applied immediately in the ViewModel and persisted locally. A PUT /users/me call is enqueued; it is sent when the network is available.


<hr>
<h1>Ethics Video</h1>
<p><a href="https://claude.ai/chat/1349eb65-972a-4c47-bae2-051c45f93374#">Link to the Ethics Video</a> <em>(Nos falta el videini)</em></p></body></html><!--EndFragment-->
</body>
</html># Sprint 3
# Implemented Business Questions
> These BQs are **different** from the ones implemented in Sprint 2. Each team member implements one BQ for this sprint.
| # | Business Question | Type | Rationale | Implemented By | Platform |
| --- | --- | --- | --- | --- | --- |
| BQ7 | What is the average time (in days) between a job offer being published and receiving its first application? | Type 2 | This metric reveals how attractive and visible a job posting is to students. A long average response time may indicate low visibility or poor offer description quality. The system aggregates timestamps from the offers and applications tables to compute this per-offer metric, helping staff optimize how and when they publish opportunities. | Santiago Reyes | Flutter |
| BQ8 | Which academic programs (careers) have the highest offer-to-application conversion rate? | Type 2 | Understanding which programs are most actively engaging with available job offers allows staff to tailor future postings and target underrepresented groups. The system cross-references student career data in the users table with application records to compute conversion ratios per program, helping the institution understand engagement by academic discipline. |  | Flutter |
| BQ9 | What percentage of applicants per job offer have a GPA above 4.0? | Type 2 | This question complements BQ2 (average GPA) by surfacing the distribution of high-performing applicants per offer. It gives staff a sharper lens to assess the academic quality of their applicant pool and adjust offer requirements accordingly. Computed from the applications table filtered by GPA threshold and grouped by offer. | | Flutter |
| BQ10 | How many applications does each student submit on average per semester? | Type 2 | This engagement metric helps the institution understand student behavior on the platform. A very low average may indicate poor discoverability or lack of interest; a very high average may suggest students are applying indiscriminately. Derived from aggregating application counts in the applications table grouped by student and semester. |  | Flutter |
| BQ11 | What is the most common rejection reason for applications per job offer? | Type 2 | Identifying recurring rejection patterns helps staff understand whether offers attract the right profiles. It can also surface feedback opportunities for students. The system aggregates rejection reasons stored in application status change records, grouped by offer. |  | Flutter |
| BQ12 | Which of the student's applied offers have been added to their calendar? | Type 2 | This question surfaces which offers a student has actively saved to their personal calendar after applying, indicating higher engagement and intent. The answer is derived from local device state (CalendarSyncManager + SharedPreferences) and displayed directly in the OfferDetailScreen as a visual indicator, making it a real-time, student-facing metric. | Isabella Lozano | Kotlin |
| BQ3 | What is the student's average performance rating broken down by evaluation dimension (overall, punctuality, quality, attitude)? | Type 2 | This question allows students to understand in which performance dimension they excel or need improvement. Computed entirely from the local Room database (completed applications with ratings), making it available offline. Displayed as a color-coded card in MyApplicationsScreen. | Nicolás Torres | Kotlin |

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
### q. **[NEW S3]** BQ8 — Career Conversion Rate Dashboard
New analytics screen showing offer-to-application conversion rates by academic program. Data served by GET /analytics/career-conversion-rate.
### r. **[NEW S3]** BQ9 — High-GPA Applicant Percentage per Offer
New analytics card integrated into the GPA dashboard showing the percentage of applicants with GPA ≥ 4.0 per offer. Data served by GET /analytics/high-gpa-percentage.
### s. **[NEW S3]** BQ10 — Applications per Student per Semester
New analytics screen showing average application volume per student grouped by semester. Data served by GET /analytics/applications-per-student.
### t. **[NEW S3]** BQ11 — Most Common Rejection Reason per Offer
New analytics screen surfacing the most frequent rejection reason per offer. Computed from the backend rejection reason field.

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
### g. My Applications with Status Overview
Students can view all their submitted applications in a dedicated screen. Each application card displays the offer title, current status (pending/accepted/rejected/completed), and submission date. A summary header shows the count of applications in each status category, giving students a quick overview of their engagement with the platform. Applications can be filtered by status via a tab selector.
### h. Edit Profile
Students can edit their personal information (name, department, language preference, dark mode) from the profile screen. Changes are validated and submitted via PUT /users/me. On success, the updated data is immediately persisted to DataStore so it is available offline on subsequent visits.
### i. Change Password
Students can change their account password from the profile screen through a dedicated form with current password, new password, and confirmation fields. The new password is validated against strength rules before submission. The request is processed via PATCH /users/me/password on Dispatchers.IO to avoid blocking the main thread.
### j. **[NEW S3]** Password Strength Indicator
Real-time password strength checklist displayed below the password field in the RegisterScreen. Each rule is shown in red when not met and green when satisfied. Rules: at least 8 characters, one uppercase letter, one lowercase letter, one number, one special character, no spaces, no emojis. The register button is only enabled when all rules pass.
### k. **[NEW S3]** Calendar Synchronization with Offline Queue
When applying to an offer, the student can toggle "Agregar al calendario" in the application dialog. If enabled, the app runs two parallel coroutines (async/await): one sends the POST /applications request to the backend, and the other inserts a native calendar event via the Android Calendar API (CalendarContract). If no calendar is available or the device is offline, the event is serialized to JSON and stored in a SharedPreferences queue (pending_calendar_events). When connectivity is restored, CalendarSyncManager.syncPendingEvents() flushes the queue automatically. The OfferDetailScreen shows a green banner ("Agregado a tu calendario") if the event was inserted successfully, or a yellow banner ("Sincronización pendiente") if it is queued.
### l. **[NEW S3]** In-Memory Offer Cache
The OfferCache Singleton stores the last successful GET /offers response in memory with a 5-minute TTL. On subsequent loads within the TTL window, offers are served from memory without a network call. If the network fails and the TTL has expired, the last known cached list is served as a stale fallback. Only if the cache is completely empty does the app fall back to the MockOfferRepository.
### m. **[NEW S3]** BQ12 — Calendar Adoption Indicator
Answers the business question: "Which of the student's applied offers have been added to their calendar?" Displayed in OfferDetailScreen as a visual badge: green if the offer was successfully added to the calendar, yellow if sync is pending. State is persisted in SharedPreferences via CalendarSyncManager and loaded on every screen open.
### n. **[NEW S3]** My Applications with Offline Support and Reactive Search
The My Applications screen persists all student applications locally in a Room database every time they are fetched from the backend. If connectivity is lost, the app displays the last saved data with an offline banner instead of showing an error. When the network is restored, data is automatically re-fetched and the local database is updated. Additionally, a search bar filters applications in real time using a reactive pipeline built with Flow and debounce, cancelling stale queries with flatMapLatest when the user types a new character before the previous filter completes.
### o. **[NEW S3]** Student Profile with Local Persistence
Student profile data (name, department, language, preferences) is saved to DataStore every time it is successfully loaded or edited. If the student opens the profile screen without a network connection, the locally persisted data is displayed instead of an error state, ensuring a seamless experience regardless of connectivity.
### p. **[NEW S3]** BQ3 — Student Performance Rating Breakdown
Answers the business question: "What is the student's average performance rating broken down by evaluation dimension?" A "MY PERFORMANCE" card is shown in MyApplicationsScreen when the student has at least one completed and rated application. The card displays four color-coded averages (overall, punctuality, quality, attitude) computed entirely from the local Room database via a SQL aggregate query, making it available even when offline.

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
The Kotlin Student App is designed with an offline-aware architecture focused on the student's core flows: browsing offers, applying, viewing their applications, and calendar synchronization. Read operations use layered caching (in-memory OfferCache and Room database) as primary fallbacks. Write operations (calendar events) are queued locally and synced when connectivity is restored.
| Feature | Connectivity Scenario | Strategy |
| --- | --- | --- |
| Student Login | Student tries to log in offline | **Requires network**: POST /auth/login requires connectivity. If the call fails, a red error message is shown. No offline fallback for first login. |
| Session Restore (Biometric) | Returning student opens app offline | **Token-based offline unlock**: JWT is stored in SharedPreferences. If a valid token exists and biometric auth succeeds, the session is restored without a network call. |
| Offer Listing | Student opens home screen offline | **In-memory cache fallback**: OfferCache Singleton serves the last known list if the network call fails. If the cache is empty, MockOfferRepository provides placeholder data. |
| Apply to Offer | Student applies while offline | **Requires network**: POST /applications requires connectivity. If the call fails, an error message is shown. The application is not queued locally. |
| My Applications | Student opens My Applications offline | **Room database fallback**: ApplicationsViewModel attempts a network fetch with up to 3 retries (exponential backoff: 1s, 2s, 4s). On failure, the last successful response stored in Room is served. An offline banner is shown. If Room is also empty, a descriptive error state is displayed. |
| Student Profile | Student opens Profile screen offline | **DataStore fallback**: ProfileViewModel reads cached user data from DataStore when the network call fails. The screen renders normally with locally persisted data and no error is shown. |
| Calendar Sync | Student applies with calendar toggle enabled, device offline or no calendar found | **Offline queue**: The calendar event is serialized to JSON and stored in SharedPreferences under pending_calendar_events. CalendarSyncManager.syncPendingEvents() is called when the app detects connectivity restoration via ConnectivityManager. |
| Offer Detail | Student opens detail screen offline | **Cache-first**: Offer data is served from OfferCache if available. The screen renders normally with cached data. |
### Connectivity Scenarios
| Scenario Name | Student opens offer list with no internet connection |
| --- | --- |
| **Quality Attributes** | Availability, resilience |
| **App Status & Context** | The student opens StudentHomeScreen while offline. The GET /offers network call fails. |
| **Systemic Reaction** | ApiOfferRepository catches the exception. If OfferCache contains a valid or stale list, it is returned and rendered normally. If the cache is empty, MockOfferRepository provides placeholder offers. No crash occurs. The student can browse offers normally. |
| Scenario Name | Student opens My Applications with no internet connection |
| --- | --- |
| **Quality Attributes** | Availability, resilience, data durability |
| **App Status & Context** | The student opens MyApplicationsScreen while offline. The GET /applications network call fails. |
| **Systemic Reaction** | ApplicationsViewModel catches the network exception and calls fallbackToLocal(). If the Room database contains previously cached applications, they are returned and the screen renders normally with a yellow offline banner: "No connection — showing saved data." The reactive search pipeline and status filter still work on the local data. If Room is empty (first-ever use with no prior connection), a descriptive error state is shown prompting the student to connect. |
| Scenario Name | Student opens Profile screen with no internet connection |
| --- | --- |
| **Quality Attributes** | Availability, usability |
| **App Status & Context** | The student opens StudentProfileScreen while offline. The GET /users/me network call fails. |
| **Systemic Reaction** | ProfileViewModel catches the exception and reads the last successfully persisted user data from DataStore. The profile screen renders normally with the cached name, department, language, and preferences. No error is shown to the user. |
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

---
# Local Storage Strategies
## Flutter — Staff App
The Flutter Staff App uses a **two-tier local storage architecture**: a key-value store for lightweight data and a structured JSON cache for lists and analytics payloads.
### Tier 1: shared_preferences (Key-Value JSON Cache)
Used for caching server responses and persisting lightweight user-facing data.
**Stored keys:**
| Key | Content | Format |
| --- | --- | --- |
| cached_offers | Last fetched list of all offers | JSON array (serialized List<OfferModel>) |
| cached_applicants_{offerId} | Applicant list per offer | JSON array (serialized List<ApplicantModel>) |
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
### Storage Summary
| Type | Technology | Purpose |
| --- | --- | --- |
| Offer & applicant cache | shared_preferences (JSON) | Offline browsing of existing data |
| Analytics cache | shared_preferences (JSON) | Offline dashboard rendering |
| Pending operations queue | shared_preferences (JSON) | Eventual write sync |
| Auth tokens | flutter_secure_storage | Secure credential persistence for biometric re-auth |
| User preferences | shared_preferences (JSON) | Dark mode, language across sessions |

---
## Kotlin — Student App
The Kotlin Student App uses a **three-tier local storage architecture** that evolved in Sprint 3 to support full offline functionality for the My Applications and Profile screens.
### Tier 1: In-Memory Cache (OfferCache Singleton)
Used for caching the offers list during an active session.
| Data | Storage | TTL |
| --- | --- | --- |
| Last fetched offers list | OfferCache (RAM) | 5 minutes |

The OfferCache Singleton stores a List<OfferModel> with a lastFetchedAt timestamp. If the age of the cache is less than 5 minutes, the repository returns it directly without a network call. After TTL expiry, the next load fetches fresh data and updates the cache. Cache is invalidated manually when the user triggers a forced refresh.
### Tier 2: Room Database (ApplicationEntity)
Used for persisting application data across sessions and app restarts, enabling full offline support in MyApplicationsScreen.

| Table | Content | Invalidation |
| --- | --- | --- |
| applications | Full application records including offer details, GPA, status, rating dimensions | Replaced on every successful network fetch (OnConflictStrategy.REPLACE) |

**ApplicationEntity** stores all fields required for offline rendering and BQ3 computation (rating, ratingPunctuality, ratingQuality, ratingAttitude, isCompleted). The DAO exposes both suspend functions for one-shot reads and Flow-based reactive queries for live UI updates.

```kotlin
@Entity(tableName = "applications")
data class ApplicationEntity(
    @PrimaryKey val id: String,
    val offerId: String,
    val status: String,
    val createdAt: String,
    val offerTitle: String?,
    val career: String?,
    val semester: Int?,
    val gpa: Float?,
    val isCompleted: Boolean,
    val rating: Float?,
    val ratingPunctuality: Float?,
    val ratingQuality: Float?,
    val ratingAttitude: Float?,
    val cachedAt: Long = System.currentTimeMillis()
)
```

**Technical decision:** Room was chosen over raw SQLite because it generates type-safe access code at compile time, integrates natively with Flow for reactive UI updates, and handles threading transparently with suspend functions.
### Tier 3: SharedPreferences (JSON + DataStore Persistence)
Used for persisting data that must survive app restarts.
| Key | Content | Format |
| --- | --- | --- |
| goatly_calendar_prefs / pending_calendar_events | Queue of calendar events pending insertion | JSON array of PendingCalendarEvent objects |
| goatly_calendar_prefs / synced_offer_ids | Set of offer IDs successfully added to calendar | StringSet |
| TokenManager keys | JWT access token | Encrypted String |
| DataStore (user_preferences) | Student name, email, department, language, dark mode | Typed Preferences (DataStore) |

DataStore is used in preference to SharedPreferences for user profile data because it is coroutine-native (no blocking reads), type-safe via Preferences keys, and handles concurrent writes safely.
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
Serialized to JSON using org.json (Android built-in) and stored under pending_calendar_events. Processed in order by syncPendingEvents().
### CRUD Operations (Cache Layer)
```kotlin
// Save calendar event to queue
fun enqueuePendingEvent(context: Context, event: PendingCalendarEvent) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val existing = getPendingEvents(context).toMutableList()
    existing.add(event)
    prefs.edit().putString(KEY_PENDING_EVENTS, serializeEvents(existing)).apply()
}
// Load pending events from queue
fun getPendingEvents(context: Context): List<PendingCalendarEvent> {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val json = prefs.getString(KEY_PENDING_EVENTS, null) ?: return emptyList()
    return deserializeEvents(json)
}
// Mark offer as synced
fun markAsSynced(context: Context, offerId: String) {
    val prefs = context.getSharedPreferences(PREFS_NAME, Context.MODE_PRIVATE)
    val synced = prefs.getStringSet(KEY_SYNCED_OFFER_IDS, emptySet())?.toMutableSet() ?: mutableSetOf()
    synced.add(offerId)
    prefs.edit().putStringSet(KEY_SYNCED_OFFER_IDS, synced).apply()
}
// Save user profile to DataStore
suspend fun saveUserPreferences(
    name: String, email: String, department: String,
    language: String, isDarkMode: Boolean
) {
    context.dataStore.edit { prefs ->
        prefs[KEY_USER_NAME]  = name
        prefs[KEY_EMAIL]      = email
        prefs[KEY_DEPARTMENT] = department
        prefs[KEY_LANGUAGE]   = language
        prefs[KEY_DARK_MODE]  = isDarkMode
    }
}
// Load user profile from DataStore (offline fallback)
suspend fun getUserPreferences(): UserPreferences {
    return context.dataStore.data.map { prefs ->
        UserPreferences(
            name       = prefs[KEY_USER_NAME]  ?: "",
            email      = prefs[KEY_EMAIL]      ?: "",
            department = prefs[KEY_DEPARTMENT] ?: "",
            language   = prefs[KEY_LANGUAGE]   ?: "es",
            isDarkMode = prefs[KEY_DARK_MODE]  ?: false
        )
    }.first()
}
// Save applications to Room
suspend fun cacheApplications(applications: List<ApplicationDto>) {
    withContext(Dispatchers.IO) {
        dao.insertAll(applications.map { it.toEntity() })
    }
}
// Load applications from Room (offline fallback)
suspend fun getCachedApplications(statusFilter: String? = null): List<ApplicationEntity> {
    return withContext(Dispatchers.IO) {
        if (statusFilter != null) dao.getByStatus(statusFilter) else dao.getAll()
    }
}
```
### Storage Summary
| Type | Technology | Purpose |
| --- | --- | --- |
| Offer list cache | OfferCache Singleton (RAM) | Fast offline offer browsing within session |
| Application records | Room Database (AppDatabase) | Full offline support for My Applications and BQ3 |
| Calendar event queue | SharedPreferences (JSON) | Pending calendar inserts across app restarts |
| Synced offer tracking | SharedPreferences (StringSet) | BQ12 indicator persistence |
| User profile | DataStore (Typed Preferences) | Offline profile rendering and cross-session persistence |
| Auth token | SharedPreferences | JWT persistence for biometric re-auth |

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

---
## Kotlin — Student App
The Kotlin app implements a **three-level caching architecture** for offer data and a **network-first with Room fallback** strategy for application data. Calendar events use a **queue-based persistence** strategy.
### Level 1 — In-Memory Cache (OfferCache Singleton)
The cache-check sequence in ApiOfferRepository.getAllSuspend() is:
1. Check OfferCache.isValid() — if the cache is fresh (< 5 min), return it immediately without a network call.
2. If stale or empty, fetch from the FastAPI backend via Retrofit.
3. On success, call OfferCache.set(offers) to update the cache and timestamp.
4. On network failure, check if OfferCache.get() is non-empty (stale fallback) — if so, return stale data. Otherwise fall back to MockOfferRepository.
```kotlin
suspend fun getAllSuspend(): List<OfferModel> {
    if (OfferCache.isValid()) {
        return OfferCache.get()
    }
    return try {
        val offers = api.getAllOffers().map { ... }
        OfferCache.set(offers)
        offers
    } catch (e: Exception) {
        if (OfferCache.get().isNotEmpty()) OfferCache.get()
        else MockOfferRepository().getAll()
    }
}

object OfferCache {
    private const val CACHE_TTL_MS = 5 * 60 * 1000L
    fun isValid(): Boolean =
        cachedOffers != null &&
        System.currentTimeMillis() - lastFetchedAt < CACHE_TTL_MS
    fun invalidate() { cachedOffers = null; lastFetchedAt = 0L }
}
```
### Level 2 — LRU Memory Cache (ApplicationsCache)
An LRU cache (LinkedHashMap, max 20 entries, 15-minute TTL) sits in front of the Room database for application detail lookups. On a cache hit, the detail screen returns in microseconds without touching the database.
### Level 3 — Room Database (ApplicationEntity)
The Room database acts as the persistent cache for the full application list. It is updated on every successful network fetch (OnConflictStrategy.REPLACE) and serves as the offline fallback when the network is unavailable.
### Level 4 — OkHttp HTTP Cache
The BQ top-offers endpoint is configured with a Cache-Control header (max-age=3600) so that Retrofit reuses the last response for up to one hour without a network call. This endpoint is the only one cached at the HTTP layer because its data changes infrequently.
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
### Four-Level Fallback Strategy for Offers
| Level | Condition | Data Source |
| --- | --- | --- |
| 1 (Fresh in-memory) | Cache age < 5 min | OfferCache (RAM) |
| 2 (Network) | Cache expired or empty | FastAPI GET /offers |
| 3 (Stale in-memory) | Network failed, cache non-empty | OfferCache (RAM, stale) |
| 4 (Mock) | Network failed, cache empty | MockOfferRepository |

### Network-First with Room Fallback for Applications
| Level | Condition | Data Source |
| --- | --- | --- |
| 1 (Network) | Connection available | FastAPI GET /applications (with retry backoff) |
| 2 (Room) | Network failed, Room non-empty | AppDatabase (persisted from last fetch) |
| 3 (Error) | Network failed, Room empty | Descriptive error state |

### Full Data Access Flow (Application Detail)
```
1. Check LRU cache (ApplicationsCache) → HIT: returns in μs
2. MISS → read from Room → HIT: returns in ms, populate LRU
3. MISS → fetch from API → save to Room + LRU → returns in s
4. Network error → if Room has data → show with offline banner
```
This guarantees the student always sees some data, even in complete offline scenarios.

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
The Kotlin app uses Kotlin Coroutines with viewModelScope for all asynchronous operations. Sprint 3 introduces three concurrency patterns: explicit Dispatchers.IO delegation, parallel async/await for calendar sync and application loading, and a reactive Flow pipeline with debounce for real-time search.
### Basic Level — withContext(Dispatchers.IO)
All network calls in ProfileViewModel use withContext(Dispatchers.IO) explicitly. The main thread never touches the network or storage.
```kotlin
fun loadProfile() {
    val token = TokenManager.getAccessToken() ?: return
    viewModelScope.launch {                           // runs on Main
        _isLoading.value = true
        try {
            val result = withContext(Dispatchers.IO) { // delegates I/O to thread pool
                api.getMe("Bearer $token")
            }
            _user.value = result                      // updates UI on Main
            withContext(Dispatchers.IO) {
                userPrefs.saveUserPreferences(...)    // persists to DataStore (I/O)
            }
        } catch (_: Exception) { ... }
        _isLoading.value = false
    }
}
```
The same pattern applies in updateProfile() and changePassword(). **Why viewModelScope and not GlobalScope:** viewModelScope is tied to the ViewModel lifecycle. If the user navigates away, the scope is cancelled automatically and the coroutine dies cleanly. GlobalScope would continue running even with no UI to consume the result.
### Intermediate Level — async/await Parallel Coroutines
ApplicationsViewModel.load() launches two coroutines in parallel inside a coroutineScope. Input: token and statusFilter. Output: applications and top offers processed together.
```kotlin
val (response, topOffersList) = coroutineScope {
    val appsDeferred = async(Dispatchers.IO) {    // child coroutine 1
        retryWithBackoff {
            RetrofitClient.api.getMyApplications(
                token = "Bearer $token",
                status = statusFilter,
                detailed = true
            )
        }
    }
    val topOffersDeferred = async(Dispatchers.IO) { // child coroutine 2
        RetrofitClient.api.getTopOffers()
    }
    Pair(appsDeferred.await(), topOffersDeferred.await()) // wait for both
}
```
Both coroutines start simultaneously. coroutineScope guarantees structured concurrency: if either fails, the other is cancelled. Total time is max(t_apps, t_topOffers) instead of t_apps + t_topOffers.

The calendar sync feature also uses the same pattern: one coroutine for POST /applications and one for the CalendarContract insert run in parallel on Dispatchers.IO.
```kotlin
val backendJob = async(Dispatchers.IO) {
    RetrofitClient.api.applyToOffer("Bearer $token", request)
}
val calendarJob = async(Dispatchers.IO) {
    if (addToCalendar) CalendarSyncManager.addOfferToCalendar(...)
    else false
}
backendJob.await()
val calendarSuccess = calendarJob.await()
```
### Advanced Level — Flow + debounce + flatMapLatest (Reactive Search)
The search bar in MyApplicationsScreen filters applications in real time. Input: _searchQuery (StateFlow updated from UI on Main thread). Output: _filteredApplications observed by the UI.
```kotlin
init {
    viewModelScope.launch {
        _searchQuery
            .debounce(500)           // waits 500ms pause before filtering
            .distinctUntilChanged()  // skips if query did not change
            .flatMapLatest { query ->   // cancels previous filter, launches new one
                _uiState.map { state ->
                    val apps = when (state) {
                        is UiState.Success -> state.response.applications
                        is UiState.SuccessOffline -> state.applications
                        else -> emptyList()
                    }
                    if (query.isEmpty()) apps
                    else apps.filter { app ->
                        app.offer.title.contains(query, ignoreCase = true) ||
                        app.career?.contains(query, ignoreCase = true) == true
                    }
                }
            }
            .collect { _filteredApplications.value = it }
    }
}
```
flatMapLatest cancels the previous filter if the user types another character before it finishes, preventing stale results from appearing in the UI.
### Retry with Exponential Backoff
```kotlin
private suspend fun <T> retryWithBackoff(
    times: Int = 3,
    initialDelayMs: Long = 1000L,
    block: suspend () -> T
): T {
    var lastException: Exception? = null
    repeat(times) { attempt ->
        try { return block() }
        catch (e: Exception) {
            lastException = e
            if (attempt < times - 1) delay(initialDelayMs * (1L shl attempt)) // 1s, 2s, 4s
        }
    }
    throw lastException!!
}
```
### ConnectivityMonitor — Real-Time Network State
```kotlin
fun observeConnectivity(context: Context): Flow<Boolean> = callbackFlow {
    val manager = context.getSystemService(Context.CONNECTIVITY_SERVICE) as ConnectivityManager
    val callback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) { trySend(true) }
        override fun onLost(network: Network) { trySend(false) }
    }
    manager.registerDefaultNetworkCallback(callback)
    awaitClose { manager.unregisterNetworkCallback(callback) }
}.distinctUntilChanged()
```
### Threading Model Summary
| Pattern | Implementation | Purpose |
| --- | --- | --- |
| **withContext(Dispatchers.IO)** | All API calls, Room reads/writes, DataStore operations | Off-main-thread I/O |
| **async/await parallel** | Calendar sync + backend apply; applications + top offers fetch | Non-blocking concurrent I/O |
| **Flow + debounce + flatMapLatest** | Real-time search in MyApplicationsScreen | Reactive, cancellation-safe filtering |
| **retryWithBackoff** | Applications fetch | Resilient network calls with exponential delay |
| **viewModelScope.launch** | All ViewModel operations | Lifecycle-safe coroutine scope |
| **StateFlow + collectAsState** | UI layer | Reactive, lifecycle-safe rendering |
| **Structured concurrency** | Coroutines inside viewModelScope | Automatic cancellation on ViewModel clear |

---
# Ethics Video
[[Link to the Ethics Video](https://claude.ai/chat/1349eb65-972a-4c47-bae2-051c45f93374#)](#) *(Nos falta el videini)*