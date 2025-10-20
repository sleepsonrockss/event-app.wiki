# LuckySpot Glossary

## People

### User
Any person or organization that uses LuckySpot. A user can be an entrant, an organizer, or an administrator.

### Entrant
A user who joins waiting lists for events and participates in lottery draws to gain entry to community events.

### Organizer
A user who creates events, manages waiting lists, conducts lottery draws, and coordinates event logistics.

### Administrator
A user with elevated privileges who moderates the platform, removes policy violations, and monitors system health.

---

## Event Profile

### Event
A community activity or class with limited capacity that uses a lottery system for fair registration. An event has a name, description, date, location, price, capacity, registration period, organizer, and an optional poster image.

### Event Name
The distinguishing title of an event (e.g., "Swimming Lessons", "Piano Classes").

### Event Description
A brief summary explaining what the event is about, who it's for, and what participants can expect.

### Event Date
The scheduled date(s) when the event will take place.

### Location
The physical place where the event will occur (e.g., "Community Center Pool").

### Price
The cost for an entrant to participate in the event.

### Capacity
The maximum number of attendees the event can accommodate.

### Registration Period
The time window during which entrants can join the waiting list. Defined by a start date/time and end date/time.

### Event Poster
An optional promotional image uploaded by the organizer to visually represent the event.

### QR Code
A scannable code that links directly to an event's details page, generated automatically when an event is created.

---

## Process

### Account
A collection of personalized data (characterized by a device ID) which defines a user on LuckySpot.

### Profile
User information including name, email, and optional phone number.

### Device Identification
The method of identifying users by their device rather than requiring username/password login.

### Notification
A message that alerts the user of critical information, such as lottery results or event updates.

---

## Lottery System

### Waiting List
A list of entrants who have expressed interest in attending an event. Entry to the waiting list is open during the registration period.

### Join Waiting List
The act of an entrant signing up to be considered for an event's lottery draw.

### Leave Waiting List
The act of an entrant removing themselves from an event's waiting list before the lottery draw.

### Waiting List Limit
An optional maximum number of entrants that can join a waiting list, set by the organizer.

### Lottery Draw
The random selection process where the system chooses a specified number of entrants from the waiting list to be invited to the event.

### Selected
Status of entrants who were randomly chosen in the lottery draw and are invited to accept or decline participation.

### Invitation
A notification sent to selected entrants asking them to accept or decline their spot in the event.

### Accept Invitation
The act of a selected entrant confirming they will attend the event, moving them to "confirmed" status.

### Decline Invitation
The act of a selected entrant rejecting their invitation, which triggers a replacement draw.

### Replacement Draw
An automatic lottery draw that occurs when a selected entrant declines, choosing another entrant from the remaining waiting list.

---

## Event Status

### Status
The current state or phase of an event.

### Registration Open
The event is currently accepting entrants to the waiting list.

### Registration Closed
The registration period has ended; no more entrants can join the waiting list.

### Lottery Pending
Registration has closed but the lottery draw has not yet been conducted.

### Lottery Complete
The organizer has conducted the lottery draw and selected entrants have been notified.

### Event Complete
The event has finished and is now in the past.

---

## Entrant Statuses

### Waiting
The entrant is on the waiting list but has not been selected in the lottery.

### Selected
The entrant was chosen in the lottery and has been sent an invitation.

### Confirmed
The entrant accepted their invitation and will attend the event.

### Declined
The entrant rejected their invitation.

### Cancelled
The organizer removed the entrant from their selected/confirmed status.

### Not Selected
The entrant was not chosen in the lottery draw.

---

## Organizer Lists

### Waiting List
All entrants who joined the event's waiting list.

### Selected List
All entrants who were chosen in the lottery draw.

### Confirmed List
All entrants who accepted their invitations (final attendee list).

### Cancelled List
All entrants who were removed by the organizer or declined invitations.

---

## Entrant Lists

### My Waiting Lists
Events where the entrant is currently on the waiting list.

### My Selected Events
Events where the entrant was chosen in the lottery and needs to respond.

### My Confirmed Events
Events the entrant accepted and will attend.

### Past Events
Events the entrant registered for that have already occurred.

---

## User Profile

### Name
The entrant's full name.

### Email
The entrant's email address (required).

### Phone Number
The entrant's phone number (optional).

### Profile Picture
A user's optional photo (placeholder avatar used if not provided).

### Notification Preferences
Settings that control which types of notifications the user receives.

---

## Geolocation (Optional Feature)

### Geolocation
The geographical location data provided by a device, indicating where an entrant joined the waiting list.

### Geolocation Requirement
An optional event setting that requires entrants to share their location to join the waiting list.

### Location Map
A map view showing where entrants joined the waiting list from (visible to organizers).

---

## Views

### Home Screen
The main landing page showing available events, a QR scanner button, and navigation to other sections.

### Event Details Screen
A screen displaying complete information about an event, including description, dates, capacity, and a "Join Waiting List" button.

### QR Scanner Screen
A camera view that allows entrants to scan event QR codes to quickly view event details.

### Profile Screen
A screen where users can view and edit their personal information (name, email, phone).

### My Events Screen
A screen showing all events the entrant has interacted with, organized by status (waiting, selected, confirmed, past).

### Create Event Screen
A multi-step form for organizers to create new events, including setting registration periods and uploading posters.

### Event Management Screen
An organizer's view for managing a specific event, viewing the waiting list, and conducting the lottery draw.

### Waiting List Screen
An organizer's view showing all entrants on an event's waiting list with their details and join times.

### Invitation Screen
A screen shown to selected entrants with options to accept or decline their invitation.

### Admin Dashboard
An administrator's view showing platform statistics, flagged events, and quick actions for moderation.

### Admin Events Screen
A list of all events on the platform with search, filter, and deletion capabilities.

### Admin Images Screen
A gallery of all uploaded event posters with the ability to view details and remove images.

---

## Popups/Dialogs

### Confirmation Dialog
A popup asking users to confirm actions like leaving a waiting list, declining an invitation, or deleting an account.

### Lottery Info Dialog
A popup explaining how the lottery system works and what happens after registration closes.

### Success Message
A brief notification (snackbar) confirming an action was successful (e.g., "Joined waiting list!").

### Error Message
A notification informing the user that an action failed and why.

---

## Technical Terms

### Firebase
The backend platform used for data storage (Firestore), image storage (Storage), and notifications (Cloud Messaging).

### Cloud Function
A serverless function that runs on Firebase to handle lottery draws, replacement draws, and notification sending.

### Device ID
A unique identifier for each device, used instead of username/password for authentication.

### CSV Export
A downloadable file format containing a list of event attendees for organizer use.

---

## Miscellaneous

### Capacity Reached
When the waiting list limit (if set) has been reached and no more entrants can join.

### Lottery Fairness
The principle that the lottery selection is truly random, giving every entrant an equal chance regardless of when they joined.

### Accessibility
The design principle ensuring the app is usable by people with disabilities and gives everyone time to register without rushing.

### Time Pressure
The stress of first-come-first-served systems that the lottery system eliminates by allowing registration over an extended period.