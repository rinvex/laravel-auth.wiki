- [Introduction](#introduction)
- [Database Considerations](#database-considerations)
- [Routing](#routing)
- [Views](#views)
- [After Resetting Passwords](#after-resetting-passwords)
- [Customization](#customization)
    - [Password Broker Customization](#password-broker-customization)
    - [Reset Email Customization](#reset-email-customization)

## Introduction

Most web applications provide a way for users to reset their forgotten passwords. Rather than forcing you to re-implement this on each application, **Rinvex Fort** provides convenient methods for sending password reminders and performing password resets.

> **Note:** Before using the password reset features of **Rinvex Fort**, your user must use the `Illuminate\Notifications\Notifiable` trait. It's already used by default for the shipped `Rinvex\Fort\Models\User` model.

## Database Considerations

Before getting started, note that your `Rinvex\Fort\Models\User` model included with **Rinvex Fort** implements the `Rinvex\Fort\Contracts\CanResetPasswordContract` contract, and uses the `Rinvex\Fort\Traits\CanResetPassword` trait to include the methods needed to implement the interface.

#### Generating The Reset Token Table Migration

Next, a table must be created to store the password reset tokens. The migration for this table is included with **Rinvex Fort** out of the box, and resides in the `vendor/rinvex/fort/database/migrations` directory. So, all you need to do is run your database migrations:

```shell
php artisan migrate
```

## Routing

**Rinvex Fort** includes `Rinvex\Fort\Http\Controllers\Frontend\PasswordResetController` class that contains the logic necessary to e-mail password reset links and reset user passwords. All of the routes needed to perform password resets already included with **Rinvex Fort** out of the box. You can just start using it smoothly.

## Views

Again, **Rinvex Fort** is shipped with all of the necessary views for password reset. These views are placed in `vendor/rinvex/fort/resources/views/frontend/passwordreset`. You are free to customize them as needed for your application.

## After Resetting Passwords

Once you have defined the routes and views to reset your user's passwords, you may simply access the route in your browser at `/passwordreset/request`. The `PasswordResetController` included with **Rinvex Fort** already includes the logic to send the password reset link e-mails and the logic to reset user passwords. After a password is reset, the user will automatically redirected to `/`.

> **Note:** By default, password reset tokens expire after one hour. You may change this via the password reset `expire` option in your `config/rinvex.fort.php` file (assuming you already published config).

## Customization

### Password Broker Customization

In your `config/rinvex.fort.php` configuration file, you may configure multiple password "brokers", which may be used to reset passwords on multiple user tables. You can customize the included `PasswordResetController` to use the broker of your choice by overriding the `broker` property:

```php
/**
 * The password broker.
 *
 * @var string
 */
protected $broker;
```

### Reset Email Customization

You may easily modify the notification class used to send the password reset link to the user. To get started, override the `sendPasswordResetNotification` method on your `User` model. Within this method, you may send the notification using any notification class you choose. The password reset `$token` array is the first argument received by the method including token hash, email, ip, agent ..etc and the second argument is the expiration time of that token:

```php
/**
 * Send the password reset notification.
 *
 * @param array  $token
 * @param string $expiration
 *
 * @return void
 */
public function sendPasswordResetNotification(array $token, $expiration)
{
    $this->notify(new PasswordResetNotification($token, $expiration));
}
```
