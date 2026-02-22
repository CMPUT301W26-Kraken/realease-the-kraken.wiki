

## User Account

| Responsibilities | Collaborators |
|------------------|---------------|
| Store authentication identity (uid/email) and basic account state(active/deleted)  | Profile |
| Link to a profile | RoleManager |
| Maintain User role(s): Entrant/Organizer/Admin | FirebaseRepository |

## Profile 

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user info shown on “View Profile” screen (name, contact, optional guardian info) | UserAccount |
|Update profile fields | FirebaseRepository |
| Request account deletion |  |

## RoleManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Determine what actions/screens a user can access (entrant vs organizer vs admin) | UserAccount |
|Enforce privilege checks (e.g., only organizer can draw lottery, only admin can manage users) | (Event ownership checks) |


## Event 

| Responsibilities | Collaborators |
|------------------|---------------|
| Determine what actions/screens a user can access (entrant vs organizer vs admin) | OrganizerAccount (or UserAccount with organizer role) |
| Store status: draft/published, registration open/closed | (Event ownership checks) | WaitingList |
| Expose actions: publish, open/close registration, delete event | QRCodeTicket |
|| LotteryManager|
|| FirebaseRepository|
|| ImageStorageService|
|| GeoLocationRule|

## WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain list of entrants who expressed interest | EntrantAccount |
|Prevent duplicates (same entrant joins twice) | LotteryManager |
| Track each entrant’s state: waiting / invited / accepted / declined / removed | GeoLocationRule |
| Provide eligible pool for lottery draws | FirebaseRepository |

## LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants from WaitingList up to capacity | WaitingList |
| Handle invitation workflow (invite → accept/decline → refill spot) | Event |
| Support redraw when someone declines or later cancels | NotificationService |
| Produce final accepted attendee list | FirebaseRepository |

## Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an offer to an entrant (“You were sampled!”)| EntrantAccount |
|Store response deadline (optional), response state: pending/accepted/declined/expired| Event |
|Update waiting list/attendee lists based on response | LotteryManager |
||NotificationService|
||FirebaseRepository|

## AttendeeList

| Responsibilities | Collaborators |
|------------------|---------------|
| Store confirmed sign-ups (accepted entrants) | Event |
| Support removal/cancellation by organizer/admin| LotterManager |
| Trigger refill process if a confirmed attendee cancels | FirebaseRepository | 
| Produce final accepted attendee list | FirebaseRepository |

## QRCodeTicket

| Responsibilities | Collaborators |
|------------------|---------------|
| Encode event identifier into QR content (eventId, or deep link) | Event |
| Decode scanned QR and resolve to the correct event | QRScannerService |
| Support “View/Generate QR code for Event” screen | FirebaseRepository | 

## QRScannerService

| Responsibilities | Collaborators |
|------------------|---------------|
| Use scanning library to read QR code | QRCodeTicket |
| Decode scanned QR and resolve to the correct event | Firebase Repository |
| Handle scan failures and invalid codes | | 

## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a message: “invited”, “not selected”, “registration closed”, “spot opened”, etc | NotificationService |
| Store read/unread state for “View Notifications” | Firebase Repository | UserAccount |
| Link notification to an event and user | Event | 
|| FirebaseRepository |


## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Create notifications for lottery results and status changes | Notification |
| Deliver notifications via in-app inbox (and optionally push later) | Firebase Repository |
| Support organizer-triggered “Create Notification for this Event” | Event |
|| UserAccount| 


## GeoLocationRule

| Responsibilities | Collaborators |
|------------------|---------------|
| Define optional geolocation requirement for joining a waiting list | LocationService|
| Validate device location against allowed region/radius (or “must be at rec centre”) | WaitingList |
| Approve/deny join request + store reason if denied | Event |

## LocationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Get device location (with permission handling) | GeoLocationEule|
| Provide current coordinates for verification | Android location APIs|

## ImageStorageService

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload organizer poster image| Event |
| Store and retrieve poster URL for event pages| FirebaseRepository |
| Replace/update poster image if organizer edits event| |


## AdminDashboard

| Responsibilities | Collaborators |
|------------------|---------------|
| List users / view user profile (admin powers) | UserAccount|
| Remove users or moderate events (if required by your design)| Profile |
| View system-level info (optional) | FirebaseRepository |



## FirebaseRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Read/write Events, WaitingLists, Invitations, Notifications, Profiles | |
| Provide real-time updates to UI (listeners) | |
| Centralize database paths and conversions (Firestore docs ↔ objects) | |

