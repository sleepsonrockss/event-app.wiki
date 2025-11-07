# Work Distribution



## Work Distribution by Feature

### 👤 Entrant Features (11 stories) - Tanisha & Sahil

#### Tanisha Dhull (5 stories)
- **US 01.01.03** - Browse available events
- **US 01.01.04** - Filter events by interests
- **US 01.02.02** - Update profile information
- **US 01.02.03** - View event history
- **US 01.02.04** - Delete profile

**Files:** `SettingsActivity.java`, `EntrantBrowseEventsActivity.java`, `JoinedEventsAdapter.java`

#### Sahil Fidhaullah (6 stories)
- **US 01.01.01** - Join waiting list
- **US 01.01.02** - Leave waiting list
- **US 01.02.01** - Provide personal information
- **US 01.06.01** - Scan QR code to view event
- **US 01.06.02** - Sign up from event details
- **US 01.07.01** - Device-based identification

**Files:** `SplashActivity.java`, `ProfileSetupActivity.java`, `MainActivity.java`, `EventListAdapter.java`, `QRService.java`, `Navigator.java`, `PermissionManager.java`

---

### 🔧 Admin Features (8 stories) - Devesh

#### Devesh Balaji Kotapally (8 stories)
- **US 03.01.01** - Remove events
- **US 03.02.01** - Remove profiles
- **US 03.03.01** - Remove images
- **US 03.04.01** - Browse all events
- **US 03.05.01** - Browse all profiles
- **US 03.06.01** - Browse uploaded images
- **US 03.12.01** - Flag high cancellation events
- **US 03.13.01** - Export platform reports

**Files:** `AdminHomeActivity.java`, `AdminBrowseEventsActivity.java`, `AdminEventDetailsActivity.java`, `AdminBrowseUsersActivity.java`, `AdminBrowseImagesActivity.java`, `AdminEventAdapter.java`, `UserAdapter.java`, `ReportExporter.java`

**Documentation:** CRC Cards, UML Class Diagram, JavaDocs, GitHub Wiki

---

### 📅 Organizer Features (8 stories) - Animesh & Gurkeerat

#### Animesh Tirkey (4 stories)
- **US 02.01.01** - Create event & generate QR code
- **US 02.01.04** - Set registration period
- **US 02.04.01** - Upload event poster
- **US 02.05.03** - Draw replacement entrants

**Files:** `CreateEventActivity.java`, `EventCreatedActivity.java`, `FirestoreEntrantsRepository.java` (replacement logic)

#### Gurkeerat Kakar (4 stories)
- **US 02.02.01** - View waiting list entrants
- **US 02.02.03** - Enable/disable geolocation
- **US 02.03.01** - Limit waiting list capacity
- **US 02.06.01** - View chosen entrants
- **US 02.06.02** - View cancelled entrants

**Files:** `OrganizerCreateEventActivity.java`, `OrganizerEntrantsListActivity.java`, `EntrantsListViewModel.java`, `EntrantsRepository.java`, `FirestoreEntrantsRepository.java`, `EntrantsAdapter.java`, `EntrantsFilter.java`, `OrganizerEventAdapter.java`

---

### 🧪 Testing & Design - Amaan

#### Amaan Khan
**Testing:**
- Unit tests for core models (`UserTest`, `EventTest`)
- UI tests for Activities
- Test data preparation
- Bug reporting and tracking

**Design:**
- UI mockups in Figma (14+ screens)
- Storyboards for user flows
- Design system and color palette
- Asset preparation
