# Work Distribution - Part 4

## Work Distribution by Feature

### Entrant Features (10 more stories) - Tanisha & Sahil

#### Tanisha Dhull (5 stories)
- **US 01.04.01** - Receive notification when chosen (lottery won)
- **US 01.04.02** - Receive notification when not chosen (lottery lost)
- **US 01.04.03** - Opt out of notifications
- **US 01.05.01** - Get another chance if the user declines
- **US 01.05.02** - Accept invitation to register

**Files:** `NotificationFragment.java`, `NotificationAdapter.java`, `MyEventsActivity.java`, `InvitationsActivity.java`, `NotificationService.java

#### Sahil Fidhaullah (5 more stories)
- **US 01.05.03** - Decline invitation when chosen
- **US 01.05.04** - View total entrants on waiting list
- **US 01.05.05** - View lottery selection criteria
- **US 01.03.01** - Receive notifications on app
- **US 01.03.02** - View notification history

**Files:** `EventDetailsActivity.java`, `NotificationRepository.java`, `InvitationAdapter.java`, `AcceptDeclineHandler.java`

---

### Admin Features (9 stories) - Devesh

#### Devesh Balaji Kotapally (9 stories)
- **US 03.07.01** - Remove organizers violating policy
- **US 03.08.01** - Review notification logs
- **US 03.09.01** - View geolocation audit logs
- **US 03.10.01** - Create notification templates
- **US 03.11.01** - Manage notification templates
- **US 03.14.01** - View replacement draw logs
- **UI Enhancement** - Replace emojis with Material icons
- **UI Enhancement** - Browse events filters (Cancelled, Flagged)
- **Bug Fix** - Cascade delete (notifications, images) when user deleted

**Files:** `AdminHomeActivity.java`, `AdminNotificationLogsActivity.java`, `AdminGeolocationAuditActivity.java`, `AdminNotificationTemplatesActivity.java`, `AdminBrowseUsersActivity.java`, `AdminBrowseImagesActivity.java`, `AdminBrowseEventsActivity.java`, `NotificationLogAdapter.java`, `GeolocationAuditAdapter.java`, `ImageAdapter.java`

**Documentation:** Updated CRC Cards, UML updates, GitHub Wiki maintenance

---

### Organizer Features (12 stories) - Animesh & Gurkeerat

#### Animesh Tirkey (6 stories)
- **US 02.04.02** - Update event poster
- **US 02.05.01** - Send notification to chosen entrants
- **US 02.05.02** - Sample specified number of attendees (lottery)
- **US 02.06.03** - View final enrolled list
- **US 02.06.04** - Cancel entrants who didn't sign up
- **US 02.06.05** - Export enrolled entrants as CSV

**Files:** `OrganizerEventDetailsActivity.java`, `QRCodeGenerator.java

#### Gurkeerat Kakar (6 stories)
- **US 02.02.02** - View entrant locations on map
- **US 02.07.01** - Send notification to all on waiting list
- **US 02.07.02** - Send notification to all selected entrants
- **US 02.07.03** - Send notification to cancelled entrants
- **US 02.08.01** - View replacement draw log
- **Bug Fix** - Replacement draw timing logic (wait for accept/decline)

**Files:** `ViewEntrantMapActivity.java`, `ViewEntrantsActivity.java", `NotificationService.java`, `EntrantListAdapter.java`


---

### 🧪 Testing, Design & Integration - Amaan

#### Amaan Khan

**Testing:**
- Unit tests for the notification system
- Unit tests for lottery logic
- UI tests for accept/decline flow
- Integration tests for replacement draw
- Admin feature testing (logs, audits, templates)
- Bug verification and regression testing

**Design:**
- Updated UI mockups for notifications
- Storyboards for lottery and replacement flows
- Admin panel UI refinements
- Icon replacements (Material Design icons)
- Accessibility improvements

**Documentation:**
- User guides for organiser features
- Admin panel documentation
- Testing reports
- Bug tracking and issue management

### Amaan
**Focus:** Testing, design, and integration
- Comprehensive test coverage
- UI/UX design and mockups
- System integration
- Documentation

---

## Critical Bug Fixes (Part 4)

1. **Replacement Draw Timing** (Gurkeerat) - Fixed logic to wait for accept/decline before allowing replacement draw
2. **Emoji Removal** (Devesh) - Replaced all emojis with Material Design icons throughout admin and organiser features
3. **Cascade Delete** (Devesh) - Implemented proper cascade deletion of notifications and images when users are deleted
4. **Filter Functionality** (Devesh) - Fixed notification log filters and added cancelled/flagged event filters

