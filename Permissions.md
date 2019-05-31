## Overview
Permissions are what allow or prohibit a user to perform certain tasks with their account. To enable permissions, you must have MySQL enabled or all permissions (`*`) will be granted to the user as default.<br />
Permissions are stored in the MySQL table "users" in the column "permissions". Permissions are formatted in the following manner: `[PERMISSION 1],[PERMISSION 2],[...]`<br />
Note that latter permissions will overwrite former permissions. EX: `DISALLOW:/,ALLOW:/admin/users/default/` will forbid a user from accessing or modifying any files not in the '/admin/users/default/' folder.<br />
<br />
Permissions were introduced in version 0.2.5 along with multiple user accounts.
## Values
### Global Permissions
* `*` Grant all permissions. (Does not apply to folder permissions)
### Folder Permissions
* `ALLOW:[LOC]` Allow a certain location to be accessed and modified. (Applies to sub directories as well)
* `DISALLOW:[LOC]` Prohibit a certain location to be accessed and modified. (Applies to sub directories as well)
### Administration Permissions
* `CREATE_ACCOUNTS` Create new user accounts.