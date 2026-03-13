## UserAccount

| Responsibilities | Collaborators |
|------------------|---------------|
| Store authentication identity (`uid`, `email`) and account state (`active`, `deleted`) | Profile, DeviceIdentity |
| Maintain assigned roles (`entrant`, `organizer`, `admin`) | RoleManager |
| Store notification preference / opt-out setting | NotificationService |

## DeviceIdentity

| Responsibilities | Collaborators |
|------------------|---------------|
| Store device-based identity used instead of username/password | UserAccount |
| Link a device to a user account | UserAccount |
| Validate returning device identity when the app is reopened | UserAccount, FirebaseRepository |

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store user information such as name, contact info, optional guardian info | UserAccount |
| Store optional interests and availability preferences for event filtering | EventCatalog |
| Update profile fields or request account deletion | UserAccount, AdminModerationService |

## RoleManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Determine which actions a user can perform based on role | UserAccount |
| Enforce privilege checks for entrant, organizer, and admin actions | UserAccount, Event, AdminModerationService |
| Enforce organizer ownership checks on event-management actions | UserAccount, Event |

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event data such as title, description, location, dates, capacity, and organizer | UserAccount |
| Maintain event status (`draft`, `published`, `registration_open`, `registration_closed`) | WaitingList, LotteryManager |
| Support event operations such as publish, close registration, and delete | QRCodeTicket, ImageStorageService, GeoLocationRule |

## EventCatalog

| Responsibilities | Collaborators |
|------------------|---------------|
| Browse all published events available to entrants | Event, FirebaseRepository |
| Filter events by interests, availability, or registration status | Event, Profile |
| Provide event search/list results to the rest of the app | Event |

## WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain the set of entrants who expressed interest in an event | UserAccount, Event |
| Prevent duplicate joins and enforce waitlist limits if enabled | Event, UserAccount |
| Provide the eligible entrant pool for lottery draws | LotteryManager, GeoLocationRule |

## LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants from the waiting list up to event capacity | WaitingList, Event |
| Manage redraws when invitees decline or confirmed attendees cancel | Invitation, AttendeeList |
| Produce the final accepted attendee list | AttendeeList, NotificationService, FirebaseRepository |

## Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an offer sent to a selected entrant | UserAccount, Event |
| Store invitation state (`pending`, `accepted`, `declined`, `expired`) and response deadline | LotteryManager |
| Trigger acceptance or replacement workflow based on entrant response | LotteryManager, AttendeeList, NotificationService |

## AttendeeList

| Responsibilities | Collaborators |
|------------------|---------------|
| Store confirmed attendees for an event | Event, UserAccount |
| Track attendee check-in status for the event | Event |
| Handle attendee cancellation/removal and trigger refill if needed | LotteryManager |
| Provide the final attendee list for export | CSVExportService |

## QRCodeTicket

| Responsibilities | Collaborators |
|------------------|---------------|
| Encode an event identifier or deep link into a QR code | Event |
| Represent the QR code associated with a specific event | Event |
| Support organizer QR generation and entrant event access via scan | QRScannerService |

## QRScannerService

| Responsibilities | Collaborators |
|------------------|---------------|
| Read QR codes using the app's scanning library | QRCodeTicket |
| Decode scanned QR content and resolve it to the correct event | QRCodeTicket, Event |
| Handle invalid or unsupported QR scans | QRCodeTicket |

## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a message such as `invited`, `not selected`, `registration closed`, or `spot opened` | NotificationService |
| Store recipient, related event, timestamp, and read/unread state | UserAccount, Event |
| Support display in the user's in-app notification inbox | UserAccount |

## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Create notifications for lottery results, invitation responses, and event updates | Notification, Event, Invitation |
| Respect user opt-out settings when sending notifications | UserAccount |
| Support organizer-triggered notifications to entrants for an event | Event, WaitingList, AttendeeList |
| Record notification history for later admin review | AdminModerationService, FirebaseRepository |

## GeoLocationRule

| Responsibilities | Collaborators |
|------------------|---------------|
| Define whether an event requires geolocation verification | Event |
| Validate a user's location before allowing them onto a waiting list | LocationService, WaitingList |
| Approve or deny join requests based on location rules | Event, WaitingList |

## LocationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve the device's current location with permission handling | GeoLocationRule |
| Provide coordinates for geolocation verification | GeoLocationRule |
| Report when location is unavailable or permission is denied | GeoLocationRule |

## ImageStorageService

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload and store organizer poster images for events | Event |
| Replace or remove event poster images when edited or moderated | Event, AdminModerationService |
| Return stored poster URLs/paths for event display | Event, FirebaseRepository |

## AdminModerationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Browse and remove users, events, or uploaded images | UserAccount, Profile, Event, ImageStorageService |
| Disable organizers or moderate accounts that violate policy | UserAccount, RoleManager |
| Review system notification history and moderation-relevant records | NotificationService, FirebaseRepository |

## CSVExportService

| Responsibilities | Collaborators |
|------------------|---------------|
| Export the final attendee list in CSV format | AttendeeList, Event |
| Format attendee data consistently for export | AttendeeList, UserAccount |
| Provide export output for organizer or admin use | AttendeeList |

## FirebaseRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Read and write core application data in Firebase/Firestore | UserAccount, Profile, Event, WaitingList, Invitation, AttendeeList, Notification |
| Provide real-time listeners/updates to keep app data current | Event, WaitingList, Notification |
| Centralize mapping between Firestore documents and application objects | UserAccount, Event, Invitation, Notification |
