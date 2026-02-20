## User

| Responsibilities | Collaborators |
|------------------|---------------|
| Base class for users | |
| Admin field is true if admin, false if not | |
| Contains user profile data | |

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
