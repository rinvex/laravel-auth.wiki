## Table Of Contents

- [Introduction](#introduction)
- [Usage](#usage)
- [Database Considerations](#database-considerations)
- [Routing](#routing)
- [Views](#views)
- [After Verifying Phones](#after-verifying-phones)
- [Customization](#customization)
- [Phone Verification Notification Customization](#phone-verification-notification-customization)

## Introduction

**Rivnex Fort** makes it simple to offer two-factor authentication to your users. Two-factor authentication provides your users additional account security by requiring them to provide a token during login in addition to their username and password. This token is generally retrieved from an application or SMS on their cellphone.

By default, **Rivnex Fort** uses Authy as the two-factor authentication provider. However, you are free to implement your own two-factor authentication provider if you wish.

Before enabling two-factor authentication, you should populate the `AUTHY_SECRET` environment variable in your application's `.env` file with the value of your Authy API token.

It's important for not just enterprise applications to have two factor authentication, but all kinds of web applications. Rather than forcing you to re-implement this on each application, **Rinvex Fort** provides convenient methods for sending verification reminders and performing phone verifications. Phone verification is optional unless the user wants to activate Two-Factor phone authentication, in such case it's required and mandatory.

If the user changed profile's country or phone number, the Two-Factor phone authentication will be automatically disabled, and his previous phone verification will be invalidated, so it's required to verify phone again, and re-enable Two-Factor phone authentication manually.

> **Note:** Before using the phone verification features of **Rinvex Fort**, your user must use the `Illuminate\Notifications\Notifiable` trait. It's already used by default for the shipped `Rinvex\Fort\Models\User` model.

## Usage

After configuring your `AUTHY_SECRET` environment variable, you should make sure that `twofactor.providers` option of your configuration in `config/rinvex.fort.php` file contains at least `"totp"` entry.

When two-factor authentication is initially enabled on an account, an emergency login token will be displayed to the user which they should store in a secure password manager. This token may be used to login to the application in the event that the user loses their cellphone.

## Database Considerations

Before getting started, note that your `Rinvex\Fort\Model\User` model included with **Rinvex Fort** implements the `Rinvex\Fort\Contracts\CanVerifyPhoneContract` contract, and uses the `Rinvex\Fort\Traits\CanVerifyPhone` trait to include the methods needed to implement the interface.

## Routing

**Rinvex Fort** includes `Rinvex\Fort\Http\Controllers\Frontend\PhoneVerificationController` class that contains the logic necessary to phone verifications and verify the verification tokens. All of the routes needed to perform password resets already included with **Rinvex Fort** out of the box. You can just start using it smoothly.

## Views

Again, **Rinvex Fort** is shipped with all of the necessary views for phone verification. These views are placed in `vendor/rinvex/fort/resources/views/frontend/verification/phone`. You are free to customize them as needed for your application.

## After Verifying Phones

If you are fine with the pre-defined routes and views to verify your user's phones, you may simply access the route in your browser at `/verification/phone/request`. The `PhoneVerificationController` included with **Rinvex Fort** already includes the logic to send the verification tokens and the logic to verify user phones. After a phone is verified, the user will automatically redirected to `/`.

> **Note:** By default, phone verification tokens expire after two minutes maximum. This is critical for security reasons.

## Customization

### Phone Verification Notification Customization

You may easily modify the notification class used to send the phone verification to the user. To get started, override the `sendPhoneVerificationNotification` method on your `User` model. Within this method, you may send the notification using any notification class you choose. The phone verification `$method` is the first argument received by the method which could be either `'sms'` or `'call'` and the second argument is the force flag which indicated whether to force sending token over cellphone network or use in-app notification if available:

```php
/**
 * Send the phone verification notification.
 *
 * @param bool   $force
 * @param string $method
 *
 * @return void
 */
public function sendPhoneVerificationNotification($force, $method)
{
    $this->notify(new PhoneVerificationNotification($force, $method));
}
```
