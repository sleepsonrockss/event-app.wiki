# LuckySpot CRC Cards
---

## Entrant

### HomeActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display list of available events from EventController | EventController |
| Display search bar for filtering events | Event |
| Display "Scan QR Code" button | QRScannerActivity |
| Allow user to select an event and navigate to EventDetailsActivity | EventDetailsActivity |
| Display bottom navigation (Home, My Events, Profile) | MyEventsActivity, ProfileActivity |

**User Stories:** US 01.01.03

---

### EventDetailsActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display event information (name, description, date, price, capacity) from EventController | EventController |
| Display event poster image | Event |
| Display registration period and waiting list status | WaitingListController |
| Display "Join Waiting List" or "Leave Waiting List" button based on user status | |
| Take user input to join or leave waiting list | |
| Send join/leave request to WaitingListController | |
| Display "How the Lottery Works" information dialog | |

**User Stories:** US 01.01.01, US 01.01.02, US 01.06.02, US 01.05.04, US 01.05.05

---

### QRScannerActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Request camera permission | PermissionManager |
| Display camera preview for QR scanning | |
| Parse scanned QR code and extract eventId | EventController |
| Navigate to EventDetailsActivity with scanned event | EventDetailsActivity |
| Handle invalid QR codes with error messages | |
| Display "Enter Code Manually" option | |

**User Stories:** US 01.06.01

---

### MyEventsActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display tabs for event status (Waiting, Selected, Confirmed, Past) | EventController |
| Display list of events user has joined | Event |
| Show user's status for each event (waiting, selected, confirmed, declined) | WaitingListController |
| Allow user to select an event and navigate to EventDetailsActivity | EventDetailsActivity |
| Display lottery outcome for each event | |

**User Stories:** US 01.02.03

---

### InvitationActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display invitation details when user is selected in lottery | LotteryController |
| Display event information for selected event | Event |
| Display response deadline | |
| Take user input to accept or decline invitation | |
| Send accept/decline decision to LotteryController | |
| Display confirmation message after user responds | |

**User Stories:** US 01.05.02, US 01.05.03

---

### ProfileActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display user profile information (name, email, phone) from ProfileController | ProfileController |
| Allow user to edit profile information | Profile |
| Take user input for profile updates | |
| Validate email format and phone number | |
| Send profile updates to ProfileController | |
| Display "Delete Account" button | |
| Handle delete account confirmation dialog | |

**User Stories:** US 01.02.01, US 01.02.02, US 01.02.04

---

## Organizer

### CreateEventActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display multi-step form for event creation | EventController |
| Take input for event details (name, description, date, price, capacity) | Event |
| Take input for registration period (start date/time, end date/time) | |
| Take input for waiting list limit (optional) | |
| Allow organizer to upload event poster | PosterController |
| Validate form inputs (dates, capacity, etc.) | |
| Send complete event data to EventController | |
| Generate and display QR code after event creation | QRCodeController |

**User Stories:** US 02.01.01, US 02.01.04, US 02.03.01, US 02.04.01

---

### EventManagementActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display event overview (status, waiting list count, capacity) | EventController |
| Display "Conduct Lottery Draw" section after registration closes | LotteryController |
| Take input for number of winners to select | |
| Send lottery draw request to LotteryController | |
| Display quick action buttons (View Waiting List, View QR Code, Share Event) | WaitingListActivity, QRCodeActivity |
| Allow organizer to edit event details | CreateEventActivity |

**User Stories:** US 02.02.01, US 02.05.02

---

### WaitingListActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display list of all entrants on waiting list from WaitingListController | WaitingListController |
| Display filter tabs (All, Selected, Confirmed, Cancelled) | |
| Display search bar for finding entrants | |
| Display entrant details (name, email, join date, status) | Profile |
| Allow organizer to view entrant locations on map (if geolocation enabled) | MapController |
| Allow organizer to send notifications to all entrants | NotificationController |
| Export list to CSV | CsvExporter |

**User Stories:** US 02.02.01, US 02.02.02, US 02.06.01, US 02.06.02, US 02.06.03

---

### SelectedEntrantsActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display list of selected entrants from LotteryController | LotteryController |
| Display response status (pending, accepted, declined) for each entrant | |
| Allow organizer to cancel non-responsive entrants | |
| Take input to trigger replacement draw when entrant is cancelled | |
| Display final confirmed attendees list | |
| Export confirmed list to CSV | CsvExporter |

**User Stories:** US 02.06.01, US 02.06.03, US 02.06.04, US 02.06.05

---

## Administrator

### AdminDashboardActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display platform statistics (total events, users, organizers) | AdminController |
| Display flagged events (high cancellation rates) | AnalyticsController |
| Display quick action buttons (Browse Events, Browse Users, Browse Images, Reports) | AdminEventsActivity, AdminImagesActivity |
| Show recent activity summary | |

**User Stories:** US 03.04.01, US 03.12.01

---

### AdminEventsActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display list of all events on platform from AdminController | AdminController |
| Display search and filter options | Event |
| Allow admin to view event details | EventDetailsActivity |
| Allow admin to delete events with confirmation dialog | |
| Send delete request to AdminController | |
| Display flagged events with warning indicators | |

**User Stories:** US 03.01.01, US 03.04.01

---

### AdminImagesActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display grid of all uploaded event posters from AdminController | AdminController |
| Display image metadata (uploader, date, size, associated event) | PosterController |
| Allow admin to view full-size image | |
| Allow admin to delete images with confirmation dialog | |
| Send delete request to AdminController | |

**User Stories:** US 03.03.01, US 03.06.01

---

## Controllers

### EventController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Get list of events from EventDB | EventDB |
| Create new event and store in EventDB | Event |
| Update event details in EventDB | |
| Delete event from EventDB | |
| Filter events by status (open, closed, completed) | |
| Sort events by date, name, or capacity | |
| Provide event details to Activities | HomeActivity, EventDetailsActivity, MyEventsActivity |
| Validate event data (dates, capacity, etc.) | |

**User Stories:** US 01.01.03, US 02.01.01, US 02.01.04

---

### WaitingListController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Add user to event waiting list in WaitingListDB | WaitingListDB |
| Remove user from waiting list in WaitingListDB | Profile |
| Get waiting list count for an event | Event |
| Get list of entrants for organizer view | |
| Check if user is already on waiting list (prevent duplicates) | |
| Enforce waiting list capacity limits | |
| Capture geolocation when user joins (if enabled) | GeoController |

**User Stories:** US 01.01.01, US 01.01.02, US 01.05.04, US 02.02.01, US 02.03.01

---

### LotteryController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Conduct lottery draw by randomly selecting N entrants from waiting list | WaitingListDB |
| Store selected entrants in SelectionDB | SelectionDB |
| Send "winner" notifications to selected entrants | NotificationController |
| Send "not selected" notifications to remaining entrants | |
| Handle accept/decline responses from entrants | |
| Trigger replacement draw when entrant declines | |
| Update entrant status (pending, accepted, declined, cancelled) | |
| Provide selected and confirmed lists to organizer | |

**User Stories:** US 02.05.02, US 02.05.03, US 01.05.01, US 01.05.02, US 01.05.03

---

### ProfileController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Get user profile from ProfileDB | ProfileDB |
| Create new profile for first-time user | Profile |
| Update profile information in ProfileDB | |
| Delete profile and all associated data from ProfileDB | |
| Validate email format | |
| Validate phone number format (optional) | |
| Store device ID for user identification | DeviceIdProvider |
| Manage notification preferences | NotificationController |

**User Stories:** US 01.02.01, US 01.02.02, US 01.02.04, US 01.07.01

---

### NotificationController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Send push notifications via Firebase Cloud Messaging | NotificationDB |
| Send lottery winner notifications | Profile |
| Send lottery loser notifications | |
| Send organizer custom messages to entrants | |
| Store notification tokens for each user | |
| Check user notification preferences before sending | |
| Log all sent notifications for admin review | AdminController |

**User Stories:** US 01.04.01, US 01.04.02, US 01.04.03, US 02.05.01, US 02.07.01

---

### QRCodeController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Generate QR code for event (encode eventId) | Event |
| Provide QR code image for download/sharing | |
| Parse scanned QR code and extract eventId | EventController |
| Validate QR code format | |
| Handle invalid or expired QR codes | |

**User Stories:** US 02.01.01, US 01.06.01

---

### PosterController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Upload event poster image to Firebase Storage | PosterDB |
| Update existing poster image | Event |
| Delete poster image from storage | |
| Validate image file type (JPG, PNG only) | |
| Validate image file size (max 5MB) | |
| Compress images before upload | |
| Provide image URLs to Activities | |

**User Stories:** US 02.04.01, US 02.04.02, US 03.03.01

---

### AdminController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Get all events, users, and images for admin view | EventDB, ProfileDB, PosterDB |
| Delete events from EventDB | Event |
| Delete user profiles from ProfileDB | Profile |
| Delete images from PosterDB | |
| Get platform statistics (user count, event count, etc.) | AnalyticsController |
| Get flagged events (high cancellation rates) | |
| Generate platform usage reports | |

**User Stories:** US 03.01.01, US 03.02.01, US 03.03.01, US 03.04.01, US 03.12.01, US 03.13.01

---

### AnalyticsController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Calculate event cancellation rates | SelectionDB |
| Flag events with cancellation rate >30% | Event |
| Calculate platform-wide statistics | EventDB, ProfileDB |
| Generate reports for admin dashboard | AdminController |
| Track lottery draw success rates | |

**User Stories:** US 03.12.01, US 03.13.01

---

## Database / Storage

### EventDB
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Store event data in Firebase Firestore | EventDBConnector |
| Retrieve event data from Firestore | Event |
| Update event data in Firestore | |
| Delete event data from Firestore | |

---

### WaitingListDB
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Store waiting list entries in Firebase Firestore | WaitingListDBConnector |
| Retrieve waiting list for an event | WaitingListController |
| Add user to waiting list | Profile |
| Remove user from waiting list | |
| Store optional geolocation data | |

---

### SelectionDB
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Store lottery selection results in Firebase Firestore | SelectionDBConnector |
| Update selection status (pending, accepted, declined, cancelled) | LotteryController |
| Retrieve selected entrants for an event | |
| Retrieve confirmed attendees list | |

---

### ProfileDB
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Store user profile data in Firebase Firestore | ProfileDBConnector |
| Retrieve user profile by device ID | Profile |
| Update profile information | |
| Delete profile and associated data | |
| Store notification tokens | |

---

### PosterDB
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Store poster images in Firebase Storage | PosterDBConnector |
| Retrieve poster image URLs | PosterController |
| Delete poster images from storage | |

---

### NotificationDB
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Log all sent notifications in Firebase Firestore | NotificationDBConnector |
| Store notification metadata (recipient, type, timestamp, message) | NotificationController |
| Retrieve notification logs for admin review | AdminController |

---

### EventDBConnector
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Connect to Firebase Firestore database | EventDB |

---

### WaitingListDBConnector
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Connect to Firebase Firestore database | WaitingListDB |

---

### SelectionDBConnector
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Connect to Firebase Firestore database | SelectionDB |

---

### ProfileDBConnector
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Connect to Firebase Firestore database | ProfileDB |

---

### PosterDBConnector
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Connect to Firebase Storage | PosterDB |

---

### NotificationDBConnector
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Connect to Firebase Firestore database | NotificationDB |

---

## Model Classes

### Event
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Keep event name | |
| Keep event description | |
| Keep event date/time | |
| Keep event location | |
| Keep event price | |
| Keep event capacity | |
| Keep registration start date/time | |
| Keep registration end date/time | |
| Keep waiting list limit (optional) | |
| Keep event poster URL | |
| Keep event status (open, closed, completed) | |
| Keep QR code URL | |
| Keep organizer ID | |

---

### Profile
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Keep user name | |
| Keep user email | |
| Keep user phone number (optional) | |
| Keep device ID | DeviceIdProvider |
| Keep notification token | |
| Keep notification preferences | |
| Keep event participation history | Event |

---

## Utility Classes

### DeviceIdProvider
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Generate unique device ID for user identification | ProfileController |
| Detect first-time vs returning users | |
| Provide stable device ID across app sessions | |

**User Stories:** US 01.07.01

---

### PermissionManager
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Request camera permission for QR scanning | QRScannerActivity |
| Request location permission for geolocation | GeoController |
| Request notification permission (Android 13+) | NotificationController |
| Handle permission denials gracefully | |
| Check if permissions are granted before operations | |

---

### CsvExporter
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Generate CSV file from entrant list | WaitingListActivity |
| Format data with proper delimiters | |
| Provide save/share functionality | |
| Handle large lists efficiently | |

**User Stories:** US 02.06.05


---

*Last Updated: Project Part 2 - Initial Design Phase*
