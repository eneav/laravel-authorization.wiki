# Quick Start
Starting with laravel-authorization is as simple as extending the `User` model that provides the package or implement the `Authorizable` interface:
``` php
use Enea\Authorization\Models\User as Authorizable;

class User extends Authorizable {
    //
}
```
Or in case you need to customize your user model, you can implement the `Authorizable` interface:
``` php
use Enea\Authorization\Contracts\Authorizable as AuthorizableContract;
use Enea\Authorization\Traits\Authorizable;
use Illuminate\Auth\Authenticatable;
use Illuminate\Contracts\Auth\Authenticatable as AuthenticatableContract;
use Illuminate\Database\Eloquent\Model;

class User extends Model implements AuthenticatableContract, AuthorizableContract
{
    use Authenticatable, Authorizable;
}
```
## Checks
There are some methods available for checking roles and permissions:

Method            | Parameter       | Return
------------------|-----------------|------------------
cant              | permission-name | boolean
cannot            | permission-name | boolean
isMemberOf        | role-name       | boolean
isntMemberOf      | role-name       | boolean

### Example
```php
// verify if a user has a permission
$user->cant('permission-name');
// verify if a user does not have a permission
$user->cannot('permission-name');
// Verify if a user is a member of a role
$user->isMemberOf('role-name');
// verify if a user is not a member of a role
$user->isntMemberOf('role-name');
```
On the other hand, a role can only have permissions:
```php
// verify if a role has a permission
$role->cant('permission-name');
// verify if a role does not have a permission
$role->cannot('permission-name');
```

## Assignment
The way in which roles and permits are granted is simplified, both can be granted through the `grant` method in your model:
```php
// grant an authorization to user
$user->grant($authorization);
// grant multiple authorizations to user
$user->grantMultiple([$permission, $role]);
// grant a permission to role
$role->grant($permission);
// grant multiple permissions to role
$user->grantMultiple([$firstPermission, $secondPermission]);
```
## Revocation
To revoke a permission or role of a model, you must use the `revoked` method:
```php
// revoke an authorization of a user
$user->revoke($authorization);
// revoke multiple authorizations of a user
$user->revokeMultiple([$permission, $role]);
// revoke a permission of a role
$role->revoke($permission);
// revoke multiple permissions of a role
$user->revokeMultiple([$firstPermission, $secondPermission]);
```