**Rinvex Fort** raises a variety of [events](https://laravel.com/docs/5.3/events) during the authentication process. You may attach listeners to these events in your `EventServiceProvider`:

```php
// Authentication events
$dispatcher->listen('rinvex.fort.auth.user', __CLASS__.'@authUser');
$dispatcher->listen('rinvex.fort.auth.login', __CLASS__.'@authLogin');
$dispatcher->listen('rinvex.fort.auth.failed', __CLASS__.'@authFailed');
$dispatcher->listen('rinvex.fort.auth.lockout', __CLASS__.'@authLockout');
$dispatcher->listen('rinvex.fort.auth.unverified', __CLASS__.'@authUnverified');
$dispatcher->listen('rinvex.fort.auth.autologout', __CLASS__.'@authAutoLogout');
$dispatcher->listen('rinvex.fort.auth.attempt', __CLASS__.'@authAttempt');
$dispatcher->listen('rinvex.fort.auth.logout', __CLASS__.'@authLogout');
$dispatcher->listen('rinvex.fort.auth.valid', __CLASS__.'@authValid');

// Two-Factor required events
$dispatcher->listen('rinvex.fort.twofactor.required', __CLASS__.'@twoFactorRequired');

// Two-Factor backup verify events
$dispatcher->listen('rinvex.fort.twofactor.backup.verify.start', __CLASS__.'@twoFactorBackupVerifyStart');
$dispatcher->listen('rinvex.fort.twofactor.backup.verify.failed', __CLASS__.'@twoFactorBackupVerifyFailed');
$dispatcher->listen('rinvex.fort.twofactor.backup.verify.success', __CLASS__.'@twoFactorBackupVerifySuccess');

// Two-Factor phone register events
$dispatcher->listen('rinvex.fort.twofactor.phone.register.start', __CLASS__.'@twoFactorPhoneRegisterStart');
$dispatcher->listen('rinvex.fort.twofactor.phone.register.failed', __CLASS__.'@twoFactorPhoneRegisterFailed');
$dispatcher->listen('rinvex.fort.twofactor.phone.register.success', __CLASS__.'@twoFactorPhoneRegisterSuccess');

// Two-Factor phone verify events
$dispatcher->listen('rinvex.fort.twofactor.phone.verify.start', __CLASS__.'@twoFactorPhoneVerifyStart');
$dispatcher->listen('rinvex.fort.twofactor.phone.verify.failed', __CLASS__.'@twoFactorPhoneVerifyFailed');
$dispatcher->listen('rinvex.fort.twofactor.phone.verify.success', __CLASS__.'@twoFactorPhoneVerifySuccess');

// Two-Factor phone delete events
$dispatcher->listen('rinvex.fort.twofactor.phone.delete.start', __CLASS__.'@twoFactorPhoneDeleteStart');
$dispatcher->listen('rinvex.fort.twofactor.phone.delete.failed', __CLASS__.'@twoFactorPhoneDeleteFailed');
$dispatcher->listen('rinvex.fort.twofactor.phone.delete.success', __CLASS__.'@twoFactorPhoneDeleteSuccess');

// Two-Factor TOTP verify events
$dispatcher->listen('rinvex.fort.twofactor.totp.verify.start', __CLASS__.'@twoFactorTotpVerifyStart');
$dispatcher->listen('rinvex.fort.twofactor.totp.verify.failed', __CLASS__.'@twoFactorTotpVerifyFailed');
$dispatcher->listen('rinvex.fort.twofactor.totp.verify.success', __CLASS__.'@twoFactorTotpVerifySuccess');

// Registration events
$dispatcher->listen('rinvex.fort.register.start', __CLASS__.'@registerStart');
$dispatcher->listen('rinvex.fort.register.success', __CLASS__.'@registerSuccess');
$dispatcher->listen('rinvex.fort.register.social.start', __CLASS__.'@registerSocialStart');
$dispatcher->listen('rinvex.fort.register.social.success', __CLASS__.'@registerSocialSuccess');

// Reset password events
$dispatcher->listen('rinvex.fort.passwordreset.start', __CLASS__.'@passwordResetStart');
$dispatcher->listen('rinvex.fort.passwordreset.success', __CLASS__.'@passwordResetSuccess');

// Email verification events
$dispatcher->listen('rinvex.fort.emailverification.start', __CLASS__.'@emailVerificationStart');
$dispatcher->listen('rinvex.fort.emailverification.success', __CLASS__.'@emailVerificationSuccess');

// Ability events
$dispatcher->listen('rinvex.fort.ability.granting', __CLASS__.'@abilityGranting');
$dispatcher->listen('rinvex.fort.ability.granted', __CLASS__.'@abilityGranted');
$dispatcher->listen('rinvex.fort.ability.revoking', __CLASS__.'@abilityRevoking');
$dispatcher->listen('rinvex.fort.ability.revoked', __CLASS__.'@abilityRevoked');

$dispatcher->listen('rinvex.fort.ability.entity.creating', __CLASS__.'@abilityCreating');
$dispatcher->listen('rinvex.fort.ability.entity.created', __CLASS__.'@abilityCreated');
$dispatcher->listen('rinvex.fort.ability.entity.updating', __CLASS__.'@abilityUpdating');
$dispatcher->listen('rinvex.fort.ability.entity.updated', __CLASS__.'@abilityUpdated');
$dispatcher->listen('rinvex.fort.ability.entity.deleting', __CLASS__.'@abilityDeleting');
$dispatcher->listen('rinvex.fort.ability.entity.deleted', __CLASS__.'@abilityDeleted');

// Roles events
$dispatcher->listen('rinvex.fort.role.assigning', __CLASS__.'@roleAssigning');
$dispatcher->listen('rinvex.fort.role.assigned', __CLASS__.'@roleAssigned');
$dispatcher->listen('rinvex.fort.role.syncing', __CLASS__.'@roleSyncing');
$dispatcher->listen('rinvex.fort.role.synced', __CLASS__.'@roleSynced');
$dispatcher->listen('rinvex.fort.role.removing', __CLASS__.'@roleRemoving');
$dispatcher->listen('rinvex.fort.role.removed', __CLASS__.'@roleRemoved');

$dispatcher->listen('rinvex.fort.role.entity.creating', __CLASS__.'@roleCreating');
$dispatcher->listen('rinvex.fort.role.entity.created', __CLASS__.'@roleCreated');
$dispatcher->listen('rinvex.fort.role.entity.updating', __CLASS__.'@roleUpdating');
$dispatcher->listen('rinvex.fort.role.entity.updated', __CLASS__.'@roleUpdated');
$dispatcher->listen('rinvex.fort.role.entity.deleting', __CLASS__.'@roleDeleting');
$dispatcher->listen('rinvex.fort.role.entity.deleted', __CLASS__.'@roleDeleted');

// Users events
$dispatcher->listen('rinvex.fort.user.entity.creating', __CLASS__.'@userCreating');
$dispatcher->listen('rinvex.fort.user.entity.created', __CLASS__.'@userCreated');
$dispatcher->listen('rinvex.fort.user.entity.updating', __CLASS__.'@userUpdating');
$dispatcher->listen('rinvex.fort.user.entity.updated', __CLASS__.'@userUpdated');
$dispatcher->listen('rinvex.fort.user.entity.deleting', __CLASS__.'@userDeleting');
$dispatcher->listen('rinvex.fort.user.entity.deleted', __CLASS__.'@userDeleted');

// Persistences events
$dispatcher->listen('rinvex.fort.persistence.entity.creating', __CLASS__.'@persistenceCreating');
$dispatcher->listen('rinvex.fort.persistence.entity.created', __CLASS__.'@persistenceCreated');
$dispatcher->listen('rinvex.fort.persistence.entity.updating', __CLASS__.'@persistenceUpdating');
$dispatcher->listen('rinvex.fort.persistence.entity.updated', __CLASS__.'@persistenceUpdated');
$dispatcher->listen('rinvex.fort.persistence.entity.deleting', __CLASS__.'@persistenceDeleting');
$dispatcher->listen('rinvex.fort.persistence.entity.deleted', __CLASS__.'@persistenceDeleted');
```
