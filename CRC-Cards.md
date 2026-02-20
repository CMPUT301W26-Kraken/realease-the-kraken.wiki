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
| Store authentication identity (uid/email) and basic account state(active/deleted)  | Profile |
| Link to a profile | RoleManager |
| Maintain User role(s): Entrant/Organizer/Admin | FirebaseRepository |
