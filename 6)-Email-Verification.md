- [Introduction](#introduction)
- [Database Considerations](#database-considerations)
    - [Generating The Email Verification Token Table Migration](#generating-the-email-verification-token-table-migration)
- [Routing](#routing)
- [Views](#views)
- [After Verifying Emails](#after-verifying-emails)
- [Customization](#customization)
    - [Email Verifier Broker Customization](#email-verifier-broker-customization)
    - [Reset Email Customization](#reset-email-customization)

## Introduction

Most web applications provide a way for users to verify their email addresses. Rather than forcing you to re-implement this on each application, **Rinvex Fort** provides convenient methods for sending verification reminders and performing email verifications.

Email verifications could be enabled or disabled through config options, and when enabled users must verify their emails before being able to login.

If the user changed email address, the previous email verification will be invalidated, and another validation process has to be gone though; Otherwise it won't be possible to re-login again after session expires without such email re-verification.

> **Note:** Before using the email verification features of **Rinvex Fort**, your user must use the `Illuminate\Notifications\Notifiable` trait. It's already used by default for the shipped `Rinvex\Fort\Models\User` model.

## Database Considerations

Before getting started, note that your `Rinvex\Fort\Model\User` model included with **Rinvex Fort** implements the `Rinvex\Fort\Contracts\CanVerifyEmailContract` contract, and uses the `Rinvex\Fort\Traits\CanVerifyEmail` trait to include the methods needed to implement the interface.

### Generating The Email Verification Token Table Migration

Next, a table must be created to store the email verification tokens. The migration for this table is included with **Rinvex Fort** out of the box, and resides in the `vendor/rinvex/fort/database/migrations` directory. So, all you need to do is run your database migrations:

```shell
php artisan migrate
```

## Routing

**Rinvex Fort** includes `Rinvex\Fort\Http\Controllers\Frontend\EmailVerificationController` class that contains the logic necessary to e-mail verification links and verify the verification tokens. All of the routes needed to perform email verifications already included with **Rinvex Fort** out of the box. You can just start using it smoothly.

## Views

Again, **Rinvex Fort** is shipped with all of the necessary views for email verification. These views are placed in `vendor/rinvex/fort/resources/views/frontend/verification/email`. You are free to customize them as needed for your application.

## After Verifying Emails

If you are fine with the pre-defined routes and views to verify your user's email addresses, you may simply access the route in your browser at `/verification/email/request`. The `EmailVerificationController` included with **Rinvex Fort** already includes the logic to send the verification link e-mails and the logic to verify user email addresses. After an email is verified, the user will automatically redirected to `/`.

> **Note:** By default, email verification tokens expire after one hour. You may change this via the email verification `expire` option in your `config/rinvex.fort.php` file (assuming you already published config).

## Customization

### Email Verifier Broker Customization

In your `config/rinvex.fort.php` configuration file, you may configure multiple email verifier "brokers", which may be used to verify emails on multiple user tables. You can customize the included `EmailVerificationController` to use the broker of your choice by overriding the `broker` property:

```php
/**
 * The broker name.
 *
 * @var string
 */
protected $broker;
```

### Reset Email Customization

You may easily modify the notification class used to send the email verification link to the user. To get started, override the `sendEmailVerificationNotification` method on your `User` model. Within this method, you may send the notification using any notification class you choose. The email verifier `$token` array is the first argument received by the method including token hash, email, ip, agent ..etc and the second argument is the expiration time of that token:

```php
/**
 * Send the email verification notification.
 *
 * @param array  $token
 * @param string $expiration
 *
 * @return void
 */
public function sendEmailVerificationNotification(array $token, $expiration)
{
    $this->notify(new EmailVerificationNotification($token, $expiration));
}
```
