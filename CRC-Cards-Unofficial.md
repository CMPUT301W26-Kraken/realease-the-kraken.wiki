## UserAccount

| Responsibilities | Collaborators |
|------------------|---------------|
| Store authentication identity (`uid`, `email`) and account state (`active`, `disabled`, `deleted`) | Profile, DeviceIdentity |
| Link account to profile and device identity | Profile, DeviceIdentity |
| Hold assigned roles (`entrant`, `organizer`, `admin`) for authorization checks | RoleManager |

## DeviceIdentity

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate and persist unique device identifier for passwordless identity | UserAccount |
| Bind device identifier to a user account | UserAccount |
| Validate returning device identity during app startup | UserAccount |

## Profile

| Responsibilities | Collaborators |
|------------------|---------------|
| Store profile data (name, email, phone, optional guardian info) | UserAccount |
| Update editable profile fields | UserAccount |
| Request profile/account deletion | UserAccount, AdminModerationService |

## RoleManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Determine access rights for entrant/organizer/admin actions | UserAccount |
| Enforce privilege checks (e.g., draw lottery, moderate users/events) | UserAccount, Event, AdminModerationService |
| Enforce organizer ownership checks on event-management actions | Event, UserAccount |

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Store event metadata (name, description, schedule, location, capacity, price, organizer) | UserAccount |
| Maintain event lifecycle (`draft`, `published`, `registration_open`, `registration_closed`, `cancelled`) | WaitingList, LotteryManager |
| Expose event operations (`publish`, `open/close registration`, `delete`) | WaitingList, QRCodeTicket, ImageStorageService, GeoLocationRule |

## WaitingList

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain list of entrants interested in an event | WaitingListEntry, UserAccount, Event |
| Prevent duplicate joins and enforce optional waitlist limits | WaitingListEntry, Event |
| Provide eligible entrant pool for lottery draws | LotteryManager, WaitingListEntry |

## WaitingListEntry

| Responsibilities | Collaborators |
|------------------|---------------|
| Record entrant join intent with timestamp | WaitingList, UserAccount |
| Store per-entrant waitlist state (`waiting`, `withdrawn`) | WaitingList |
| Store optional join location for geolocation-enabled events | GeoLocationRule, LocationService |

## LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Randomly select entrants from waiting list up to available capacity | WaitingList, Event |
| Manage replacement draws when invitees decline/cancel | Invitation, EnrollmentList, WaitingList |
| Produce final selected/accepted lists for organizers | EnrollmentList, Event, NotificationService |

## Invitation

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent an offer to a selected entrant | UserAccount, Event |
| Track invitation state (`pending`, `accepted`, `declined`, `expired`) and optional response deadline | LotteryManager |
| Trigger enrollment on accept or replacement draw on decline/expiry | EnrollmentList, LotteryManager, NotificationService |

## EnrollmentList

| Responsibilities | Collaborators |
|------------------|---------------|
| Store confirmed attendees for an event | Event, UserAccount |
| Handle attendee cancellation/removal by organizer/admin | LotteryManager, RoleManager |
| Trigger refill process when a confirmed seat opens | LotteryManager, Invitation |
| Provide final attendee list for export | CSVExportService |

## QRCodeTicket

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR/deep-link payload for a specific event | Event |
| Decode payload to resolve event identifier | QRScannerService |
| Support organizer “view/generate QR” workflow | Event |

## QRScannerService

| Responsibilities | Collaborators |
|------------------|---------------|
| Scan QR codes using Android scanning libraries | QRCodeTicket |
| Validate scanned payload and resolve target event | QRCodeTicket, Event |
| Handle invalid/expired/unrecognized QR scans | QRCodeTicket |

## Notification

| Responsibilities | Collaborators |
|------------------|---------------|
| Represent a user message (`invited`, `not selected`, `registration closed`, `spot opened`, etc.) | NotificationService |
| Store read/unread status and timestamp | UserAccount |
| Link notification to event and recipient | Event, UserAccount |

## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Create/send notifications for lottery, invitation, and event status changes | Notification, Event, Invitation |
| Support organizer broadcast to waiting/invited/cancelled groups | Event, WaitingList, EnrollmentList |
| Respect user notification preferences and app opt-out settings | UserAccount |
| Write auditable notification records | NotificationLog |

## NotificationLog

| Responsibilities | Collaborators |
|------------------|---------------|
| Store immutable log of sent notifications (sender, audience, time, event) | NotificationService, Notification |
| Support admin review/filtering of notification history | AdminModerationService |
| Provide evidence trail for moderation and disputes | AdminModerationService, Event, UserAccount |

## GeoLocationRule

| Responsibilities | Collaborators |
|------------------|---------------|
| Define optional geolocation requirement for joining a waitlist | Event |
| Validate user location against event rule (region/radius/site) | LocationService, WaitingListEntry |
| Approve/deny join attempts with reason | WaitingList, Event |

## LocationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Request/check location permission and retrieve device coordinates | GeoLocationRule |
| Provide normalized location data for rule validation | GeoLocationRule |
| Handle permission denial/location unavailable cases | GeoLocationRule |

## ImageStorageService

| Responsibilities | Collaborators |
|------------------|---------------|
| Upload event poster images | Event |
| Replace/update/delete event poster images | Event, AdminModerationService |
| Return poster URL/path for event display | Event |

## AdminModerationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Browse/remove events, profiles, and uploaded images | Event, Profile, ImageStorageService |
| Remove organizer privileges or disable violating accounts | UserAccount, RoleManager |
| Review notification logs for policy compliance | NotificationLog |

## CSVExportService

| Responsibilities | Collaborators |
|------------------|---------------|
| Export final accepted attendee list as CSV | EnrollmentList, Event |
| Format required attendee fields consistently | EnrollmentList, UserAccount |
| Provide export output for organizer/admin use | EnrollmentList |
