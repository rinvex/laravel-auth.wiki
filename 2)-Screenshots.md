### Login

**Route URI:** `/auth/login`

**Route name:** `rinvex.fort.auth.login` 

```php
\Rinvex\Fort\Http\Controllers\AuthenticationController::showLogin
````
![Rinvex Fort - Login](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/login.png)

### Logout

**Route URI:** `/auth/logout`

**Route name:** `rinvex.fort.auth.logout` 

```php
\Rinvex\Fort\Http\Controllers\AuthenticationController::logout
```

### Register

**Route URI:** `/auth/register`

**Route name:** `rinvex.fort.auth.register` 

```php
\Rinvex\Fort\Http\Controllers\AuthenticationController::showRegisteration
```
![Rinvex Fort - Register](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/register.png)

### User Account

**Route URI:** `/account/page`

**Route name:** `rinvex.fort.account.page` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::showAccountUpdate
```
![Rinvex Fort - Profile](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/profile.png)

### Active Sessions

**Route URI:** `/account/sessions`

**Route name:** `rinvex.fort.account.sessions` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::showAccountSessions
```
![Rinvex Fort - Active Sessions](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/sessions.png)

### Flush Selected Session

**Route URI:** `/account/sessions/flush/{token}`

**Route name:** `rinvex.fort.account.sessions.flush` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::processSessionFlush
```
### Flush All Active Sessions

**Route URI:** `/account/sessions/flushall`

**Route name:** `rinvex.fort.account.sessions.flushall` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::processSessionFlush
```
![Rinvex Fort - Flush All Sessions](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/flushall-sessions.png)

### Enable Two-Factor TOTP

**Route URI:** `/account/twofactor/totp/enable`

**Route name:** `rinvex.fort.account.twofactor.totp.enable` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::showTwoFactorTotpEnable
```
![Rinvex Fort - Two-Factor TOTP](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/twofactor-totp.png)

### Disable Two-Factor TOTP

**Route URI:** `/account/twofactor/totp/disable`

**Route name:** `rinvex.fort.account.twofactor.totp.disable` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::processTwoFactorTotpDisable
```
### Backup Two-Factor TOTP

**Route URI:** `/account/twofactor/totp/backup`

**Route name:** `rinvex.fort.account.twofactor.totp.backup` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::processTwoFactorTotpBackup
```
![Rinvex Fort - Two-Factor Backup](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/twofactor-backup.png)

### Enable Two-Factor Phone

**Route URI:** `/account/twofactor/phone/enable`

**Route name:** `rinvex.fort.account.twofactor.phone.enable` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::processTwoFactorPhoneEnable
```
### Disable Two-Factor Phone

**Route URI:** `/account/twofactor/phone/disable`

**Route name:** `rinvex.fort.account.twofactor.phone.disable` 

```php
\Rinvex\Fort\Http\Controllers\AccountController::processTwoFactorPhoneDisable
```
### Request Password Reset

**Route URI:** `/password/request`

**Route name:** `rinvex.fort.password.request` 

```php
\Rinvex\Fort\Http\Controllers\ResetterController::showPasswordResetRequest
```
![Rinvex Fort - Request Password Reset](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/request-password-reset.png)

### Password Reset

**Route URI:** `/password/reset`

**Route name:** `rinvex.fort.password.reset` 

```php
\Rinvex\Fort\Http\Controllers\ResetterController::showPasswordReset
```
![Rinvex Fort - Password Reset](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/password-reset.png)

### Request Email Verification

**Route URI:** `/verification/email`

**Route name:** `rinvex.fort.verification.email` 

```php
\Rinvex\Fort\Http\Controllers\VerificationController::showEmailVerificationRequest
```
![Rinvex Fort - Request Email Verification](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/request-email-verification.png)

### Email Verification

**Route URI:** `/verification/email/verify`

**Route name:** `rinvex.fort.verification.email.verify` 

```php
\Rinvex\Fort\Http\Controllers\VerificationController::processEmailVerification
```

### Request Phone Verification

**Route URI:** `/verification/phone`

**Route name:** `rinvex.fort.verification.phone` 

```php
\Rinvex\Fort\Http\Controllers\VerificationController::showPhoneVerificationRequest
```
![Rinvex Fort - Request Phone Verification](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/request-phone-verification.png)

### Phone Verification

**Route URI:** `/verification/phone/verify`

**Route name:** `rinvex.fort.verification.phone.verify` 

```php
\Rinvex\Fort\Http\Controllers\VerificationController::showPhoneVerification
```
![Rinvex Fort - Phone Verification](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/phone-verification.png)

### Alert Messages

![Rinvex Fort - Success Alert](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/alert-success.png)

![Rinvex Fort - Warning Alert](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/alert-warning.png)

![Rinvex Fort - Failure Alert](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/alert-failure.png)

