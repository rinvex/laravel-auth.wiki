## Login

**Route URI:** `/auth/login`

**Route name:** `rinvex.fort.frontend.auth.login` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\AuthenticationController::form
````
![Rinvex Fort - Login](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/login.png)

## Logout

**Route URI:** `/auth/logout`

**Route name:** `rinvex.fort.frontend.auth.logout` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\AuthenticationController::logout
```

## Register

**Route URI:** `/auth/register`

**Route name:** `rinvex.fort.frontend.auth.register` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\RegistrationController::form
```
![Rinvex Fort - Register](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/register.png)

## User Settings

**Route URI:** `/user/settings`

**Route name:** `rinvex.fort.frontend.user.settings` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\UserSettingsController::edit
```
![Rinvex Fort - Profile](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/profile.png)

## Active Sessions

**Route URI:** `/user/sessions`

**Route name:** `rinvex.fort.frontend.user.sessions` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\UserSessionsController::index
```
![Rinvex Fort - Active Sessions](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/sessions.png)

## Flush Sessions

**Route URI:** `/user/sessions/flush`

**Route name:** `rinvex.fort.frontend.user.sessions.flush` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\UserSessionsController::flush
```
![Rinvex Fort - Flush All Sessions](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/flushall-sessions.png)

## Enable Two-Factor TOTP

**Route URI:** `/user/twofactor/totp/enable`

**Route name:** `rinvex.fort.frontend.user.twofactor.totp.enable` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\TwoFactorSettingsController::enableTotp
```
![Rinvex Fort - Two-Factor TOTP](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/twofactor-totp.png)

## Disable Two-Factor TOTP

**Route URI:** `/user/twofactor/totp/disable`

**Route name:** `rinvex.fort.frontend.user.twofactor.totp.disable` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\TwoFactorSettingsController::disableTotp
```

## Backup Two-Factor TOTP

**Route URI:** `/user/twofactor/totp/backup`

**Route name:** `rinvex.fort.frontend.user.twofactor.totp.backup` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\TwoFactorSettingsController::backupTotp
```
![Rinvex Fort - Two-Factor Backup](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/twofactor-backup.png)

## Enable Two-Factor Phone

**Route URI:** `/user/twofactor/phone/enable`

**Route name:** `rinvex.fort.frontend.user.twofactor.phone.enable` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\TwoFactorSettingsController::enablePhone
```

## Disable Two-Factor Phone

**Route URI:** `/user/twofactor/phone/disable`

**Route name:** `rinvex.fort.frontend.user.twofactor.phone.disable` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\TwoFactorSettingsController::disablePhone
```

## Password Reset Request

**Route URI:** `/passwordreset/request`

**Route name:** `rinvex.fort.frontend.passwordreset.request` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\ResetterController::request
```
![Rinvex Fort - Request Password Reset](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/request-password-reset.png)

## Password Reset Process

**Route URI:** `/passwordreset/reset`

**Route name:** `rinvex.fort.frontend.passwordreset.reset` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\PasswordResetController::reset
```
![Rinvex Fort - Password Reset](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/password-reset.png)

## Email Verification Request

**Route URI:** `/verification/email/request`

**Route name:** `rinvex.fort.frontend.verification.email.request` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\EmailVerificationController::request
```
![Rinvex Fort - Request Email Verification](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/request-email-verification.png)

## Email Verification Process

**Route URI:** `/verification/email/verify`

**Route name:** `rinvex.fort.frontend.verification.email.verify` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\EmailVerificationController::verify
```

## Phone Verification Request

**Route URI:** `/verification/phone/request`

**Route name:** `rinvex.fort.frontend.verification.phone.request`

```php
\Rinvex\Fort\Http\Controllers\Frontend\PhoneVerificationController::request
```
![Rinvex Fort - Request Phone Verification](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/request-phone-verification.png)

## Phone Verification Process

**Route URI:** `/verification/phone/verify`

**Route name:** `rinvex.fort.frontend.verification.phone.verify` 

```php
\Rinvex\Fort\Http\Controllers\Frontend\PhoneVerificationController::verify
```
![Rinvex Fort - Phone Verification](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/phone-verification.png)

## Alert Messages

![Rinvex Fort - Success Alert](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/alert-success.png)

![Rinvex Fort - Warning Alert](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/alert-warning.png)

![Rinvex Fort - Failure Alert](https://rinvex.com/assets/frontend/layout/img/products/rinvex-fort/alert-failure.png)

