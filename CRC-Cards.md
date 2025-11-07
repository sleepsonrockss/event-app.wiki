# CRC Cards (Updated)
 
> **Legend:** 🔄 = Modified | ✨ = New | ❌ = Removed/Pending


## Core Domain Classes

### Event

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| • Hold event metadata (id, eventId, name, description, location, eventDate, posterUrl, capacity, status)<br>• Track registration window (registrationStartDate, registrationEndDate)<br>• Report registration state: `isRegistrationOpen(now)`, `isRegistrationClosed(now)`<br>• Provide organizer summaries (totalSelected, totalCancelled, totalAttending counts)<br>• Track entrant count and geolocation requirements<br>🔄 **Calculate cancellation rate: `getCancellationRate()`, `hasHighCancellationRate()`**<br>✨ **Store organizerId and organizerName for filtering**<br>✨ **Maintain waiting list and signed up users lists** | • User (Organizer)<br>• WaitingEntry (subcollection)<br>• EntrantRow<br>• FirebaseFirestore<br>• FirebaseStorage<br>• EventListAdapter<br>• OrganizerEventAdapter<br>• AdminEventAdapter |

**User Stories:** US 02.01.04, US 01.01.03, US 02.06.01–02.06.03, US 02.03.01  
**Changes:** Added cancellation rate tracking, removed QRCodeGenerator (handled in EventCreatedActivity), added adapter collaborators

---

### User 🔄

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| • Represent device-identified user (userId, deviceId, name, email, phoneNumber)<br>🔄 **Support multiple roles (List<String>): entrant, organizer, admin**<br>• Track notification preferences (notificationsEnabled boolean)<br>• Maintain timestamps (createdAt, updatedAt)<br>✨ **Provide role checking methods: `isAdmin()`, `isOrganizer()`, `isEntrant()`, `hasRole(role)`**<br>✨ **Support dynamic role addition: `addRole(role)`**<br>• Update and delete profile (right to leave the app) | • UserRole (utility)<br>• ProfileSetupActivity<br>• SettingsActivity<br>• SplashActivity<br>• FirebaseAuth<br>• FirebaseFirestore<br>• UserAdapter |

**User Stories:** US 01.02.01–01.02.04, US 01.04.03, US 01.07.01  
**Changes:** Renamed from Profile to User, added multi-role support with helper methods, integrated with Firebase Auth

---

### WaitingEntry ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Store minimal join data (userId, joinedAt timestamp)**<br>✨ **Exist as Firestore subcollection document**<br>✨ **Support join/leave operations via EventListAdapter**<br>• Prevent duplicate joins through Firestore document existence check<br>• Optional: Store join geolocation if enabled | • Event<br>• User<br>• EventListAdapter<br>• EventListAdapter.EventViewHolder<br>• FirebaseFirestore |

**User Stories:** US 01.01.01–01.01.02, US 01.05.04  
**Firestore Path:** `events/{eventId}/waitingList/{userId}`  
**Changes:** Simplified DTO stored in Firestore subcollection

---

### EntrantRow ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Represent entrant with selection status (uid, name, email, status, selected, selectionTimestamp)**<br>✨ **Support filtering by status (pending, accepted, declined, cancelled)**<br>✨ **Enable organizer to view and manage entrants**<br>• Track selection state and response status<br>• Provide data for EntrantsAdapter display | • EntrantsAdapter<br>• FirestoreEntrantsRepository<br>• EntrantsListViewModel<br>• OrganizerEntrantsListActivity<br>• EntrantsFilter (enum) |

**User Stories:** US 02.02.01, US 02.06.01–02.06.04  
**Firestore Path:** `events/{eventId}/entrants/{uid}`  
**Changes:** New class, replaces Selection class

---

## Service Classes

### QRService

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| • Parse scanned QR codes and validate event IDs<br>🔄 **Use Navigator to route to event details**<br>• Validate QR code format: `isValidEventId(eventId)`<br>✨ **Process QR content: `processQrCode(context, qrContent)`**<br>• Handle invalid QR codes with error messages | • Navigator<br>• MainActivity<br>🔄 **ZXing library (via journeyapps barcodescanner)** |

**User Stories:** US 01.06.01, US 01.06.02  
**Changes:** Simplified to focus on QR parsing and validation, delegates navigation to Navigator

---

### Navigator ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Navigate to event details: `navigateToEventDetails(context, eventId)`**<br>✨ **Show invalid QR error: `showInvalidQrError(context)`**<br>• Centralize navigation logic for QR code flow<br>• Handle navigation parameters safely | • QRService<br>• MainActivity<br>• EventRepository (future) |

**User Stories:** US 01.06.01–01.06.02  
**Changes:** New class, extracted navigation logic from QRService

---

### ReportExporter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Export platform statistics to CSV**<br>✨ **Generate report with: total users, events, organizers, active events**<br>✨ **Include high cancellation events section**<br>✨ **List all events with statistics**<br>• Create timestamped report files<br>• Share reports via Intent (email, drive)<br>• Use FileProvider for secure file sharing | • AdminHomeActivity<br>• Event<br>• User<br>• FirebaseFirestore<br>• Android FileProvider |

**User Stories:** US 03.13.01 (export platform usage reports)  
**Changes:** New implementation with full CSV export functionality

---

### PermissionManager ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Check camera permission: `isCameraPermissionGranted(context)`**<br>✨ **Request camera permission: `requestCameraPermission(activity)`**<br>• Handle permission denial gracefully<br>• Provide permission rationale to users<br>• Support Android runtime permissions | • MainActivity<br>• QRService<br>• Android Permissions API |

**User Stories:** US 01.06.01 (camera for QR scanning)  
**Changes:** New class for centralized permission handling

---

### UserRole ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Define role constants: ENTRANT, ORGANIZER, ADMIN**<br>• Provide consistent role strings across app<br>• Support role-based routing and access control | • User<br>• SplashActivity<br>• ProfileSetupActivity<br>• All Activities |

**User Stories:** US 01.07.01, multi-role support  
**Changes:** New utility class centralizing role string definitions

---

## Repository & ViewModel Classes

### EntrantsRepository (Interface) ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Define contract for entrant data operations**<br>✨ **Listen to entrants with filters: `listenToEntrants(eventId, filter, callbacks)`**<br>✨ **Listen to entrant counts: `listenToCount(eventId, filter, callbacks)`**<br>✨ **Cancel entrants: `cancelEntrant(eventId, entrantId, reason, callbacks)`**<br>✨ **Promote from waitlist: `promoteNextFromWaitlist(eventId, callbacks)`** | • FirestoreEntrantsRepository<br>• EntrantsListViewModel<br>• EntrantsFilter |

**User Stories:** US 02.02.01, US 02.05.03, US 02.06.01–02.06.04  
**Changes:** New interface implementing Repository pattern for entrant management

---

### FirestoreEntrantsRepository ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Implement EntrantsRepository interface**<br>✨ **Query Firestore entrants subcollection with filters**<br>✨ **Support real-time listeners with LiveData**<br>✨ **Filter by: Selected, Pending, Accepted, Declined, Cancelled, Confirmed**<br>✨ **Handle complex queries with orderBy and whereEqualTo**<br>• Manage Firebase ListenerRegistration lifecycle<br>• Convert Firestore snapshots to EntrantRow objects | • FirebaseFirestore<br>• EntrantRow<br>• EntrantsFilter<br>• EntrantsListViewModel |

**User Stories:** US 02.02.01, US 02.06.01–02.06.04  
**Changes:** New concrete repository implementation with Firestore queries

---

### EntrantsListViewModel ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Manage UI state for entrants lists**<br>✨ **Expose LiveData observables: entrants, countLabel, loading, toast**<br>✨ **Support filter switching: `setFilter(filter)`**<br>✨ **Initialize with event ID: `init(eventId, initialFilter)`**<br>• Resubscribe to data on filter changes<br>• Handle loading states and errors<br>• Follow MVVM architecture pattern | • EntrantsRepository<br>• OrganizerEntrantsListActivity<br>• EntrantsFilter<br>• LiveData |

**User Stories:** US 02.02.01, US 02.06.01–02.06.03  
**Changes:** New ViewModel separating UI logic from Activity, implements MVVM pattern

---

### EntrantsFilter (Enum) ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Define filter options: Selected, Pending, Accepted, Declined, Cancelled, Confirmed**<br>• Provide type-safe filter enumeration<br>• Support tab-based filtering in UI | • FirestoreEntrantsRepository<br>• EntrantsListViewModel<br>• OrganizerEntrantsListActivity |

**User Stories:** US 02.06.01–02.06.04 (view different entrant states)  
**Changes:** New enum providing type-safe filter options

---

## Activity Classes

### SplashActivity 🔄

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Handle device-based authentication flow**<br>✨ **Get Android device ID (Settings.Secure.ANDROID_ID)**<br>✨ **Sign in anonymously to Firebase Auth**<br>✨ **Check if user profile exists in Firestore**<br>✨ **Route based on user role:**<br>&nbsp;&nbsp;• Admin → AdminHomeActivity<br>&nbsp;&nbsp;• Organizer → OrganizerCreateEventActivity<br>&nbsp;&nbsp;• Entrant → MainActivity<br>🔄 **Navigate to ProfileSetupActivity for new users**<br>• Show splash screen with 2-second delay | • FirebaseAuth<br>• FirebaseFirestore<br>• User<br>• UserRole<br>• ProfileSetupActivity<br>• MainActivity<br>• OrganizerCreateEventActivity<br>• AdminHomeActivity |

**User Stories:** US 01.07.01 (device-based identification)  
**Changes:** Implements complete authentication and routing logic

---

### ProfileSetupActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Collect user information (name, email, phone)**<br>✨ **Allow role selection via checkboxes (Entrant, Organizer)**<br>✨ **Validate input (email format, non-empty name)**<br>✨ **Create User object and save to Firestore**<br>✨ **Route to appropriate home screen based on selected role**<br>• Handle Firebase Auth user creation<br>• Store device ID with user profile | • FirebaseAuth<br>• FirebaseFirestore<br>• User<br>• UserRole<br>• MainActivity<br>• OrganizerCreateEventActivity |

**User Stories:** US 01.02.01 (provide personal information)  
**Changes:** New activity for first-time user onboarding

---

### MainActivity 🔄

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Serve as entrant home screen**<br>✨ **Launch QR code scanner with camera permission**<br>✨ **Process scanned QR codes via QRService**<br>• Navigate to EntrantBrowseEventsActivity<br>• Navigate to SettingsActivity<br>🔄 **Handle ActivityResultLaunchers for permissions and QR scanning**<br>✨ **Use ZXing ScanContract for QR scanning** | • QRService<br>• Navigator<br>• PermissionManager<br>• EntrantBrowseEventsActivity<br>• SettingsActivity<br>• ZXing library |

**User Stories:** US 01.06.01 (scan QR code)  
**Changes:** Integrated QR scanning, proper permission handling, navigation

---

### EntrantBrowseEventsActivity 🔄

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| • Display list of available events in RecyclerView<br>✨ **Support search functionality via EditText**<br>• Filter events by search query<br>✨ **Load events from Firestore**<br>✨ **Use EventListAdapter to display events**<br>• Show join/leave buttons for each event<br>• Navigate back to MainActivity | • EventListAdapter<br>• Event<br>• FirebaseFirestore<br>• RecyclerView<br>• MainActivity |

**User Stories:** US 01.01.03 (browse events), US 01.01.04 (filter events)  
**Changes:** Added search, proper Firestore integration, adapter usage

---

### SettingsActivity 🔄

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| • Display and update user profile (name, email, phone)<br>✨ **Load profile from Firestore**<br>✨ **Save profile updates to Firestore**<br>✨ **Display joined events history in RecyclerView**<br>✨ **Load events from waiting list subcollections**<br>✨ **Delete profile from Firestore (with cleanup)**<br>✨ **Remove user from all event waiting lists**<br>• Sign out user after profile deletion<br>• Navigate to home screen after deletion | • FirebaseAuth<br>• FirebaseFirestore<br>• User<br>• Event<br>• JoinedEventsAdapter<br>• RecyclerView<br>• MainActivity |

**User Stories:** US 01.02.02 (update profile), US 01.02.03 (event history), US 01.02.04 (delete profile)  
**Changes:** Complete profile management with history and deletion

---

### OrganizerCreateEventActivity 🔄

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display organizer's events in RecyclerView**<br>✨ **Provide Create Event button**<br>✨ **Provide View Entrants button**<br>✨ **Provide Send Notification button (TODO)**<br>✨ **Support search, filter, sort controls (TODO)**<br>• Load events from Firestore<br>• Navigate to CreateEventActivity<br>• Navigate to OrganizerEntrantsListActivity | • FirebaseFirestore<br>• OrganizerEventAdapter<br>• Event<br>• CreateEventActivity<br>• OrganizerEntrantsListActivity<br>• RecyclerView |

**User Stories:** US 02.01.01 (create event), US 02.02.01 (view entrants)  
**Changes:** Organizer dashboard with event management

---

### CreateEventActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Collect event details (name, location, capacity)**<br>✨ **Upload event poster to Firebase Storage**<br>✨ **Set event dates and times via DatePicker/TimePicker**<br>✨ **Set registration window (open/close dates)**<br>✨ **Toggle geolocation requirement via Switch**<br>✨ **Save complete Event to Firestore**<br>✨ **Navigate to EventCreatedActivity with event ID**<br>• Handle image selection from gallery<br>• Validate all inputs before saving | • FirebaseFirestore<br>• FirebaseStorage<br>• Event<br>• EventCreatedActivity<br>• DatePickerDialog<br>• TimePickerDialog |

**User Stories:** US 02.01.01 (create event), US 02.01.04 (set registration period), US 02.04.01 (upload poster), US 02.02.03 (geolocation)  
**Changes:** New activity with complete event creation flow

---

### EventCreatedActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Generate QR code for event using ZXing**<br>✨ **Display generated QR code**<br>✨ **Provide Done, Save, Share buttons**<br>✨ **Save QR code to device gallery**<br>✨ **Share QR code via Intent (TODO)**<br>• Encode event data into QR format<br>• Handle QR generation errors | • Event<br>• ZXing BarcodeEncoder<br>• MediaStore (for saving)<br>• Android Gallery |

**User Stories:** US 02.01.01 (generate QR code)  
**Changes:** New activity for QR code generation and display

---

### OrganizerEntrantsListActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display entrants in RecyclerView with tabs**<br>✨ **Support filtering: Selected, Pending, Confirmed, Cancelled**<br>✨ **Show entrant count labels**<br>✨ **Allow cancelling individual entrants**<br>✨ **Use EntrantsListViewModel for data management**<br>✨ **Use EntrantsAdapter for display**<br>• Handle loading states<br>• Show error messages via Toast | • EntrantsListViewModel<br>• EntrantsAdapter<br>• EntrantRow<br>• EntrantsFilter<br>• FirestoreEntrantsRepository<br>• RecyclerView<br>• TabLayout |

**User Stories:** US 02.02.01 (view waiting list), US 02.06.01 (view selected), US 02.06.03 (view confirmed), US 02.06.04 (cancel entrants)  
**Changes:** New activity with complete entrant management using MVVM pattern

---

### AdminHomeActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display platform statistics dashboard**<br>✨ **Show: total events, users, organizers, active events**<br>✨ **Display flagged high-cancellation events**<br>✨ **Provide Browse Events button**<br>✨ **Provide Browse Users button**<br>✨ **Provide Browse Images button**<br>✨ **Provide Generate Reports button**<br>✨ **Export platform report via ReportExporter**<br>• Load statistics from Firestore<br>• Navigate to admin browsing activities | • FirebaseFirestore<br>• Event<br>• User<br>• ReportExporter<br>• AdminBrowseEventsActivity<br>• AdminBrowseUsersActivity<br>• AdminBrowseImagesActivity |

**User Stories:** US 03.04.01 (browse events), US 03.05.01 (browse profiles), US 03.13.01 (generate reports)  
**Changes:** New activity serving as admin dashboard with statistics

---

### AdminBrowseEventsActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display all events in RecyclerView**<br>✨ **Support search by name/organizer**<br>✨ **Filter by status (All, Active, Inactive, Completed)**<br>✨ **Sort by: name, date, entrant count**<br>✨ **Navigate to AdminEventDetailsActivity on click**<br>• Load all events from Firestore<br>• Show event metadata (name, organizer, date, status, entrant count) | • FirebaseFirestore<br>• AdminEventAdapter<br>• Event<br>• AdminEventDetailsActivity<br>• RecyclerView<br>• ChipGroup<br>• TextInputEditText |

**User Stories:** US 03.01.01 (remove events), US 03.04.01 (browse events)  
**Changes:** New activity for admin event browsing with search/filter/sort

---

### AdminEventDetailsActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display detailed event information**<br>✨ **Show event poster (if available)**<br>✨ **Display organizer, dates, capacity, entrant count**<br>✨ **Show warning for high cancellation events**<br>✨ **Provide Delete Event button**<br>✨ **Delete event from Firestore with confirmation**<br>• Load event details by ID<br>• Use Glide for image loading | • FirebaseFirestore<br>• Event<br>• Glide<br>• MaterialButton<br>• AlertDialog |

**User Stories:** US 03.01.01 (remove events), US 03.04.01 (browse events)  
**Changes:** New activity to view and delete individual events

---

### AdminBrowseUsersActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display all users in RecyclerView**<br>✨ **Show user info: name, email, roles**<br>✨ **Provide delete functionality per user**<br>✨ **Confirm before deletion**<br>✨ **Delete user from Firestore**<br>• Show empty state when no users<br>• Support organizer removal (US 03.07.01) | • FirebaseFirestore<br>• UserAdapter<br>• User<br>• RecyclerView<br>• AlertDialog |

**User Stories:** US 03.02.01 (remove profiles), US 03.05.01 (browse profiles), US 03.07.01 (remove organizers)  
**Changes:** New activity for admin user management

---

### AdminBrowseImagesActivity ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Display all uploaded images in grid**<br>✨ **Show event poster images**<br>✨ **Provide delete functionality per image**<br>✨ **Delete from Firebase Storage**<br>• Load images from Storage<br>• Use Glide for image loading | • FirebaseStorage<br>• ImageAdapter<br>• Glide<br>• RecyclerView<br>• GridLayoutManager |

**User Stories:** US 03.03.01 (remove images), US 03.06.01 (browse images)  
**Changes:** New activity for admin image management

---

## Adapter Classes

### EventListAdapter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Bind Event objects to RecyclerView**<br>✨ **Display event name, description, status**<br>✨ **Show Join/Leave waiting list button**<br>✨ **Check waiting list status from Firestore**<br>✨ **Create WaitingEntry on join**<br>✨ **Delete WaitingEntry on leave**<br>✨ **Use nested EventViewHolder class** | • Event<br>• WaitingEntry<br>• FirebaseFirestore<br>• RecyclerView<br>• EntrantBrowseEventsActivity |

**User Stories:** US 01.01.01 (join), US 01.01.02 (leave), US 01.01.03 (browse)  
**Changes:** New adapter for entrant event list with join/leave functionality

---

### EventListAdapter.EventViewHolder ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Hold references to item views (tvName, tvDescription, tvStatus, btnJoinLeave)**<br>✨ **Bind Event data to views**<br>✨ **Handle join/leave button clicks**<br>✨ **Check waiting list membership**<br>✨ **Update button text based on status** | • Event<br>• WaitingEntry<br>• FirebaseFirestore<br>• EventListAdapter |

**User Stories:** US 01.01.01, US 01.01.02  
**Changes:** New ViewHolder as inner class for event items

---

### OrganizerEventAdapter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Bind Event objects for organizer view**<br>✨ **Display event name, details, attendee count**<br>✨ **Track selected event**<br>✨ **Handle event item clicks**<br>✨ **Update list dynamically: `submitList(events)`** | • Event<br>• OrganizerCreateEventActivity<br>• RecyclerView |

**User Stories:** Organizer event management  
**Changes:** New adapter for organizer's event list

---

### AdminEventAdapter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Bind Event objects for admin view**<br>✨ **Display comprehensive event info**<br>✨ **Handle event clicks for details**<br>✨ **Support list updates: `submitList(events)`** | • Event<br>• AdminBrowseEventsActivity<br>• AdminEventDetailsActivity<br>• RecyclerView |

**User Stories:** US 03.04.01 (browse events)  
**Changes:** New adapter for admin event browsing

---

### UserAdapter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Bind User objects to RecyclerView**<br>✨ **Display user name, email, roles**<br>✨ **Handle delete button clicks**<br>✨ **Invoke callback for user deletion** | • User<br>• AdminBrowseUsersActivity<br>• RecyclerView |

**User Stories:** US 03.05.01 (browse profiles), US 03.02.01 (remove profiles)  
**Changes:** New adapter for admin user list

---

### EntrantsAdapter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Bind EntrantRow objects to RecyclerView**<br>✨ **Display entrant name, email, status**<br>✨ **Show selection state (selected badge)**<br>✨ **Handle action button clicks (cancel)**<br>✨ **Update list dynamically: `submitList(entrants)`** | • EntrantRow<br>• OrganizerEntrantsListActivity<br>• RecyclerView |

**User Stories:** US 02.02.01, US 02.06.01–02.06.04  
**Changes:** New adapter for organizer entrants list with actions

---

### JoinedEventsAdapter ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Bind Event objects for settings history view**<br>✨ **Display joined event names**<br>✨ **Provide Leave button per event**<br>✨ **Delete from waiting list on leave**<br>✨ **Update list after leave** | • Event<br>• SettingsActivity<br>• FirebaseFirestore<br>• RecyclerView |

**User Stories:** US 01.02.03 (event history), US 01.01.02 (leave)  
**Changes:** New adapter for user's joined events history

---

## Firebase Classes

### FirebaseAuth ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Provide singleton instance**<br>✨ **Handle anonymous authentication**<br>✨ **Manage current user session**<br>✨ **Sign out users** | • SplashActivity<br>• ProfileSetupActivity<br>• SettingsActivity |

**User Stories:** US 01.07.01 (device-based auth)  
**Changes:** External service - Firebase Authentication SDK

---

### FirebaseFirestore ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Provide singleton instance**<br>✨ **CRUD operations on collections (users, events)**<br>✨ **Handle subcollections (waitingList, entrants)**<br>✨ **Support real-time listeners**<br>✨ **Execute queries with filters and sorting** | • All Activities<br>• All Repositories<br>• All Adapters |

**User Stories:** Data persistence layer  
**Changes:** External service - Cloud Firestore SDK

---

### FirebaseStorage ✨

| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| ✨ **Provide singleton instance**<br>✨ **Upload image files to cloud storage**<br>✨ **Generate download URLs**<br>✨ **Delete stored files**<br>✨ **Store event posters in /posters path** | • CreateEventActivity<br>• AdminBrowseImagesActivity |

**User Stories:** US 02.04.01 (upload poster), US 03.03.01 (remove images)  
**Changes:** External service - Firebase Cloud Storage SDK

---

## Summary of Changes

### 🔄 Modified Classes

| Class | Key Changes |
|-------|-------------|
| **Profile → User** | Renamed, added multi-role support with `isAdmin()`, `isOrganizer()`, `isEntrant()` helper methods |
| **WaitingListEntry → WaitingEntry** | Simplified to DTO in Firestore subcollection at `events/{eventId}/waitingList/{userId}` |
| **Selection → EntrantRow** | Restructured for organizer entrant management with status tracking |
| **Event** | Added `getCancellationRate()`, `hasHighCancellationRate()`, organizerName field |
| **SplashActivity** | Complete auth flow with device ID, Firebase Auth, and role-based routing |
| **MainActivity** | QR scanning with ZXing, proper permission handling via PermissionManager |
| **All Activities** | Integrated with Firebase, proper adapter usage, real-time listeners |

### ✨ New Classes

#### Services & Utilities
- **Navigator** - Extracted navigation logic for QR flow
- **ReportExporter** - CSV export with platform metrics and statistics
- **PermissionManager** - Centralized camera/notification permission handling
- **UserRole** - Role constants utility (ENTRANT, ORGANIZER, ADMIN)

#### Repository Pattern (MVVM)
- **EntrantsRepository** (Interface) - Repository pattern contract
- **FirestoreEntrantsRepository** - Concrete Firestore implementation
- **EntrantsListViewModel** - ViewModel with LiveData for organizer entrants
- **EntrantsFilter** (Enum) - Type-safe filter options

#### Adapters (6 new)
- **EventListAdapter** + EventViewHolder - Entrant event browsing with join/leave
- **OrganizerEventAdapter** - Organizer's event list
- **AdminEventAdapter** - Admin event browsing
- **UserAdapter** - Admin user management
- **EntrantsAdapter** - Organizer entrant list with actions
- **JoinedEventsAdapter** - User's event history

#### Activities (9 new)
**Entrant:**
- **ProfileSetupActivity** - First-time user onboarding

**Organizer:**
- **CreateEventActivity** - Complete event creation with posters
- **EventCreatedActivity** - QR code generation and display
- **OrganizerEntrantsListActivity** - Manage entrants with MVVM

**Admin:**
- **AdminHomeActivity** - Dashboard with platform statistics
- **AdminBrowseEventsActivity** - Browse/search/filter/sort events
- **AdminEventDetailsActivity** - View and delete events
- **AdminBrowseUsersActivity** - User management
- **AdminBrowseImagesActivity** - Image management

#### Firebase Integration
- **FirebaseAuth** - Anonymous authentication
- **FirebaseFirestore** - Real-time database with subcollections
- **FirebaseStorage** - Event poster storage

### ❌ Removed/Not Yet Implemented

| Class | Status |
|-------|--------|
| **LotteryService** | ❌ To be implemented - lottery drawing logic |
| **NotificationService** | ❌ To be implemented - push notifications (FCM) |
| **NotificationLog** | ❌ To be implemented - admin notification audit |
| **GeoService/MapService** | ⚠️ Optional features - geolocation tracking |
| **SearchService** | ✅ Implemented inline in activities |
| **ValidationService** | ✅ Implemented inline in activities |
| **CancellationManager** | ✅ Logic in FirestoreEntrantsRepository |
| **DeviceIdProvider** | ✅ Implemented inline in SplashActivity |
| **ErrorHandler** | ⚠️ Basic try-catch, not centralized yet |
| **CsvExporter** | ✅ Renamed to ReportExporter |
| **ImageValidator** | ✅ Implemented inline in CreateEventActivity |
| **AnalyticsService** | ⚠️ Partially implemented (cancellation rate in Event) |
| **QRCodeGenerator** | ✅ Implemented in EventCreatedActivity |



---