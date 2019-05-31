## Overview
Permissions are what allow or prohibit a user to perform certain tasks with their account. To enable permissions, you must have MySQL enabled or all permissions (`*`) will be granted to the user as default.
## Values
### Global Permissions
* `*` Grant all permissions. (Does not apply to folder permissions)
### Folder Permissions
* `ALLOW:[LOC]` Allow a certain location to be accessed and modified. (Applies to sub directories as well)
* `DISALLOW:[LOC]` Prohibit a certain location to be accessed and modified. (Applies to sub directories as well)
### Administration Permissions
* `CREATE_ACCOUNTS` Create new user accounts.