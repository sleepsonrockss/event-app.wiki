# LuckySpot - Object-Oriented Analysis (CRC Cards)


## 1. Model Classes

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

**User Stories:** US 02.01.01, US 02.01.04, US 01.01.03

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

**User Stories:** US 01.02.01, US 01.02.02, US 01.02.04

---

## 2. View Classes (Activities)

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

**User Stories:** US 01.01.01, US 01.01.02, US 01.06.02

---

### QRScannerActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Request camera permission | PermissionManager |
| Display camera preview for QR scanning | |
| Parse scanned QR code and extract eventId | EventController |
| Navigate to EventDetailsActivity with scanned event | EventDetailsActivity |
| Handle invalid QR codes with error messages | |

**User Stories:** US 01.06.01

---

### CreateEventActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display multi-step form for event creation | EventController |
| Take input for event details (name, description, date, price, capacity) | Event |
| Take input for registration period (start date/time, end date/time) | |
| Allow organizer to upload event poster | PosterController |
| Validate form inputs (dates, capacity, etc.) | |
| Send complete event data to EventController | |
| Generate and display QR code after event creation | QRCodeController |

**User Stories:** US 02.01.01, US 02.01.04, US 02.04.01

---

### EventManagementActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display event overview (status, waiting list count, capacity) | EventController |
| Display "Conduct Lottery Draw" section after registration closes | LotteryController |
| Take input for number of winners to select | |
| Send lottery draw request to LotteryController | |
| Display quick action buttons (View Waiting List, View QR Code) | WaitingListActivity |

**User Stories:** US 02.02.01, US 02.05.02

---

### WaitingListActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display list of all entrants on waiting list from WaitingListController | WaitingListController |
| Display filter tabs (All, Selected, Confirmed, Cancelled) | |
| Display entrant details (name, email, join date, status) | Profile |
| Allow organizer to send notifications to all entrants | NotificationController |

**User Stories:** US 02.02.01, US 02.06.01, US 02.06.03

---

### InvitationActivity
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Display invitation details when user is selected in lottery | LotteryController |
| Display event information for selected event | Event |
| Take user input to accept or decline invitation | |
| Send accept/decline decision to LotteryController | |
| Display confirmation message after user responds | |

**User Stories:** US 01.05.02, US 01.05.03

---

## 3. Controller Classes (Business Logic)

### EventController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Get list of events from EventDB | EventDB |
| Create new event and store in EventDB | Event |
| Update event details in EventDB | |
| Delete event from EventDB | |
| Filter events by status (open, closed, completed) | |
| Provide event details to Activities | HomeActivity, EventDetailsActivity |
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

**User Stories:** US 01.01.01, US 01.01.02, US 01.05.04, US 02.02.01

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
| Update entrant status (pending, accepted, declined) | |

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
| Store device ID for user identification | DeviceIdProvider |

**User Stories:** US 01.02.01, US 01.02.02, US 01.02.04

---

### NotificationController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Send push notifications via Firebase Cloud Messaging | NotificationDB |
| Send lottery winner notifications | Profile |
| Send lottery loser notifications | |
| Send organizer custom messages to entrants | |
| Check user notification preferences before sending | |
| Store notification tokens for each user | |

**User Stories:** US 01.04.01, US 01.04.02, US 02.05.01, US 02.07.01

---

### QRCodeController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Generate QR code for event (encode eventId) | Event |
| Provide QR code image for download/sharing | |
| Parse scanned QR code and extract eventId | EventController |
| Validate QR code format | |

**User Stories:** US 02.01.01, US 01.06.01

---

### PosterController
| **Responsibilities** | **Collaborators** |
|----------------------|-------------------|
| Upload event poster image to Firebase Storage | PosterDB |
| Update existing poster image | Event |
| Validate image file type (JPG, PNG only) | |
| Validate image file size (max 5MB) | |
| Provide image URLs to Activities | |

**User Stories:** US 02.04.01, US 02.04.02

---

## 4. Database Classes (Data Access Layer)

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
| Store notification metadata (recipient, type, timestamp) | NotificationController |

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

## 5. Utility Classes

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
| Request notification permission (Android 13+) | NotificationController |
| Handle permission denials gracefully | |

---

## Summary

### Total Core Classes: 30

**Model Classes (2):**
- Event
- Profile

**View Classes / Activities (8):**
- HomeActivity
- EventDetailsActivity
- QRScannerActivity
- CreateEventActivity
- EventManagementActivity
- WaitingListActivity
- InvitationActivity
- (Admin activities omitted for brevity - can add if needed)

**Controller Classes (7):**
- EventController
- WaitingListController
- LotteryController
- ProfileController
- NotificationController
- QRCodeController
- PosterController

**Database Classes (6 + 6 Connectors = 12):**
- EventDB + EventDBConnector
- WaitingListDB + WaitingListDBConnector
- SelectionDB + SelectionDBConnector
- ProfileDB + ProfileDBConnector
- PosterDB + PosterDBConnector
- NotificationDB + NotificationDBConnector

**Utility Classes (2):**
- DeviceIdProvider
- PermissionManager

---

## Architecture Pattern: MVC (Model-View-Controller)

**Models:** Event, Profile (data structures)

**Views:** Activities (user interface)

**Controllers:** Business logic between Views and Models, interact with Database layer

**Database Layer:** Separate layer for Firebase operations
