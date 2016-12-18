- [Introduction](#introduction)
- [Authentication Quickstart](#authentication-quickstart)
    - [Routing](#included-routing)
    - [Views](#included-views)
    - [Authenticating](#included-authenticating)
    - [Retrieving The Authenticated User](#retrieving-the-authenticated-user)
    - [Protecting Routes](#protecting-routes)
    - [Login Throttling](#login-throttling)
- [Manually Authenticating Users](#authenticating-users)
    - [Remembering Users](#remembering-users)
    - [Other Authentication Methods](#other-authentication-methods)
- [HTTP Basic Authentication](#http-basic-authentication)
    - [Stateless HTTP Basic Authentication](#stateless-http-basic-authentication)
- [Adding Custom Guards](#adding-custom-guards)
- [Adding Custom User Providers](#adding-custom-user-providers)
    - [The User Provider Contract](#the-user-provider-contract)
    - [The Authenticatable Contract](#the-authenticatable-contract)
- [Events](#events)


While **Rinvex Fort** package complies almost in every way with default Laravel authentication techniques, and considered to be fully compatible with the standard API, it provides some extra features on top of it which we'll spot the light on here, but first we must review the core foundation of [Laravel Authentication](https://laravel.com/docs/5.3/authentication).


## Introduction

> **To get started fast** this package take care of scaffolding your entire authentication system! It's shipped with all basic functionality with required routes, controllers, migrations, and other resources ready for usage.

**Rinvex Fort** makes implementing authentication very simple. In fact, almost everything is configured for you out of the box. Configuration file is located at `vendor/rinvex/fort/config/config.php` by default, but after publishing this package's configuration files via `php artisan vendor:publish --tag="config"` it will be located at `config/rinvex.fort.php`, which contains several well documented options for tweaking the behavior of the authentication services.

At its core, **Rinvex Fort**'s authentication facilities are made up of "guards" and "providers". Guards define how users are authenticated for each request. For example, **Rinvex Fort** ships with a `session` guard which maintains state using session storage and cookies. **Rinvex Fort** is built upon same functionality of vanilla Laravel application keeping the same syntax and API untouched for your convenience.

Providers define how users are retrieved from your persistent storage. **Rinvex Fort** ships with support for retrieving users using Eloquent. However, you are free to define additional providers as needed for your application.

All user sessions are handled through a precise persistence management system, that give you the ability to specify which mode you'd like to enforce over your application; **single** mode allows users to have only one active session at a time, which means the user can NOT login from multiple devices/clients concurrently, since the last login will invalidate all other active sessions. On the other hand, **multiple** acts just like normal, where users can login from multiple devices/clients at the same time, while keeping their persistence intact.

Don't worry if this all sounds confusing now! Many applications will never need to modify the default authentication configuration.

### Notes

- **Rinvex Fort** overrides implicitly the default eloquent user provider `eloquent`, the default Laravel `session` guard, and both the `auth` and the `guest` middleware automatically behind scenes.
- The new `session` guard shipped with this package checks user's state, if it's moderated then it won't be able to login. Reference: `\Rinvex\Fort\Guards\SessionGuard::login`
- Every login attempt is checked for verified email address, if it's not verified then it fails. Also it checks if Two-Factor authentication is enabled or not, if enabled it will redirect back to Two-Factor authentication form that's required before proceeding.


## Database Considerations

By default, **Rinvex Fort** includes [Eloquent](https://laravel.com/docs/5.3/eloquent) models required for manipulating users, roles, abilities, and persistence which exists under the `Rinvex\Fort\Models` namespace. These models are used with the Eloquent authentication driver. These models may be used with the default Eloquent authentication driver. If your application is not using Eloquent, you may extend **Rivnex Fort** to support `database` authentication driver which uses the Laravel query builder.

When building the database schema for the `Rinvex\Fort\Models\User` model, make sure the password column is at least 60 characters in length. Maintaining the default string column length of 255 characters would be a good choice.

Also, you should verify that your `users` (or equivalent) table contains a nullable, string `remember_token` column of 100 characters. This column will be used to store a token for users that select the "remember me" option when logging into your application.


## Authentication Quickstart

**Rinvex Fort** ships with several pre-built authentication controllers, which are located in the `Rinvex\Fort\Http\Controllers\Frontend` namespace. To describe the functionality of each controller follow this list:

- **`AuthenticationController`**: handles authentication
- **`RegistrationController`**: handles new user registration
- **`PasswordResetController`**: handles reset password process
- **`SocialAuthenticationController`**: take care of social authentication
- **`UserSessionsController`**: manage active sessions and user persistence
- **`UserSettingsController`**: contains the logic of updating user settings
- **`TwoFactorSettingsController`**: contains the logic of Two-Factor settings
- **`EmailVerificationController`**: handles email verification procedure
- **`PhoneVerificationController`**: handles phone verification procedure

As you can see, all of these controllers handles frontend functionality, while the administrative stuff quietly separated under the `Rinvex\Fort\Http\Controllers\Backend` namespace, as follows:

- **DashboardController**: Generic backend dashboard
- **AbilitiesController**: handles abilities management
- **RolesController**: handles roles management
- **UsersController**: handles users management


### Database

While **Rinvex Fort** ships with migrations for all database tables schema, you can execute these migrations through `php artisan migrate --path="vendor/rinvex/fort/database/migrations"` or publish them first if you need through `php artisan vendor:publish --tag="migrations"`. You also have the ability to change default table names from your configuration options, but make sure to make these changes before executing these migrations.

### Routing

All routes are included in the `vendor/rinvex/fort/routes/` directory, and shipped with all web accessible functionality by default. For many applications, you will not need to modify these routes at all, but you still can override them in your own application's routes file.

### Views

All required views are shipped with this package in the `vendor/rinvex/fort/resources/views` directory, and after being published via `php artisan vendor:publish --tag="views"` you can locate them in the `resources/views/vendor/rinvex/fort` directory.

All of these views use the Bootstrap CSS framework, but you are free to customize them however you wish.

### Language Phrases

Like every other resource, all phrases used in this package are shipped in English translation files, located at `vendor/rinvex/fort/resources/lang`, and after publishing it via `php artisan vendor:publish --tag="lang"` you could reach them at `resources/lang/vendor/rinvex/fort`.

### Authenticating

Now that you have routes and views setup for the included authentication controllers, you are ready to register and authenticate new users for your application! You may simply access your application in a browser since the authentication controllers already contain the logic to authenticate existing users and store new users in the database.

#### Home Route Customization

When a user is successfully authenticated, they will be redirected to the `home` route, so make sure to add a new route named `home` in your application's routes file. When a user is not successfully authenticated, they will be automatically redirected back to the login form.

#### Username Customization

By default, **Rinvex Fort** can identify the login field type whether it's `email` or `username`, use that field for authentication, and behave accordingly. 

#### Guard Customization

You may also customize the "guard" that is used to authenticate and register users. To get started, define a `guard` property on any of your controllers. The property should contain the guard name:

```php
protected $guard = 'auth';
```

#### Broker Customization

You may as well customize the "broker" that is used to reset password and verify email. To get started, define a `broker` property on your `PasswordResetController`, or `EmailVerificationController`. The property should contain the broker name:

```php
protected $broker = 'users';
```

#### Validation Rules

Almost all frontend forms has validation rules to check for correct data format, and these rules are stored in [Form Request](https://laravel.com/docs/5.3/validation#authorizing-form-requests) classes as follows:

- **`PasswordResetRequest`:** handles password reset request
- **`PasswordResetSendRequest`:** contains password reset logic
- **`EmailVerificationRequest`:** handles email verification process
- **`PhoneVerificationSendRequest`:** contains phone verification logic
- **`PhoneVerificationRequest`:** handles phone verification request
- **`TwoFactorPhoneUpdateRequest`:** takes care of Two-Factor Phone verification
- **`TwoFactorTotpUpdateRequest`:** takes care of Two-Factor TOTP verification
- **`UserAuthenticationRequest`:** handles user authentication processes
- **`UserRegistrationRequest`:** handles user registration form
- **`UserSettingsUpdateRequest`:** handles account update form

Similarly, you can find the backend validation rules under the `Rinvex\Fort\Http\Requests\Backend` namespace if needed.

#### Validation / Storage Customization

To modify the form fields that are required when a new user registers with your application, or to customize how new users are stored into your database, you may modify the `RegistrationController` class. This class is responsible for validating and creating new users of your application.

Similarly, you can modify other controllers under the `Rinvex\Fort\Http\Controllers\Frontend` namespace if needed.

The `processRegisteration` method of the `RegistrationController` is responsible for creating new `Rinvex\Fort\Models\User` records in your database using the [Eloquent ORM](https://laravel.com/docs/5.3/eloquent). You are free to modify this method according to the needs of your database.

### Retrieving The Authenticated User

You may access the authenticated user via the `Auth` facade:

```php
use Illuminate\Support\Facades\Auth;

// Get the currently authenticated user...
$user = Auth::user();

// Get the currently authenticated user's ID...
$id = Auth::id();
```

Alternatively, once a user is authenticated, you may access the authenticated user via an `Illuminate\Http\Request` instance. Remember, type-hinted classes will automatically be injected into your controller methods:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class ProfileController extends Controller
{
    /**
     * Update the user's profile.
     *
     * @param  Request  $request
     *
     * @return \Illuminate\Http\Request
     */
    public function update(Request $request)
    {
        // $request->user() returns an instance of the authenticated user...
    }
}
```

#### Determining If The Current User Is Authenticated

To determine if the user is already logged into your application, you may use the `check` method on the `Auth` facade, which will return `true` if the user is authenticated:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::check()) {
    // The user is logged in...
}
```

> Even though it is possible to determine if a user is authenticated using the `check` method, you will typically use a middleware to verify that the user is authenticated before allowing the user access to certain routes / controllers. To learn more about this, check out the documentation on [protecting routes](https://github.com/rinvex/fort/wiki/Authentication#protecting-routes).

### Protecting Routes

[Route middleware](https://laravel.com/docs/5.3/middleware) can be used to only allow authenticated users to access a given route. **Rinvex Fort** ships with an `auth` middleware, which is defined at `Rinvex\Fort\Http\Middleware\Authenticate`. Since this middleware is already registered in your HTTP kernel, all you need to do is attach the middleware to a route definition:

```php
Route::get('profile', function() {
    // Only authenticated users may enter...
})->middleware('auth');
```

Of course, if you are using [controllers](https://laravel.com/docs/5.3/controllers), you may call the `middleware` method from the controller's constructor instead of attaching it in the route definition directly:

```php
public function __construct()
{
    $this->middleware('auth');
}
```

#### Specifying A Guard

When attaching the `auth` middleware to a route, you may also specify which guard should be used to authenticate the user. The guard specified should correspond to one of the keys in the `guards` array of your `auth.php` configuration file:

```php
public function __construct()
{
    $this->middleware('auth:api');
}
```

### Login Throttling

If you are using **Rinvex Fort**'s built-in `session` guard, the `Rinvex\Fort\Traits\ThrottlesLogins` trait will already be included and ready for usage. By default, the user will not be able to login for one minute if they fail to provide the correct credentials after several attempts (configurable through `rinvex.fort.throttle` options array). The throttling is unique to the user's username / e-mail address and their IP address.


## Manually Authenticating Users

Of course, you are not required to use the authentication controllers included with **Rinvex Fort**. If you choose to remove these controllers, you will need to manage user authentication using the **Rinvex Fort** authentication classes directly. Don't worry, it's a cinch!

We will access **Rinvex Fort**'s authentication services via the `Auth` [facade](https://laravel.com/docs/5.3/facades), so we'll need to make sure to import the `Auth` facade at the top of the class. Next, let's check out the `attempt` method:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Auth;

class AuthController extends Controller
{
    /**
     * Handle an authentication attempt.
     *
     * @return Response
     */
    public function authenticate()
    {
        if (Auth::attempt(['email' => $email, 'password' => $password])) {
            // Authentication passed...
            return redirect()->intended('dashboard');
        }
    }
}
```

The `attempt` method accepts an array of key / value pairs as its first argument. The values in the array will be used to find the user in your database table. So, in the example above, the user will be retrieved by the value of the `email` column. If the user is found, the hashed password stored in the database will be compared with the hashed `password` value passed to the method via the array. If the two hashed passwords match an authenticated session will be started for the user.

The `attempt` method will return a string representing the login attempt result. It could be any of the following statuses:

- SessionGuard::AUTH_LOCKED_OUT
- SessionGuard::AUTH_UNVERIFIED
- SessionGuard::AUTH_TWOFACTOR_REQUIRED
- SessionGuard::AUTH_VALID
- SessionGuard::AUTH_FAILED

The `intended` method on the redirector will redirect the user to the URL they were attempting to access before being intercepted by the authentication middleware. A fallback URI may be given to this method in case the intended destination is not available.

#### Specifying Additional Conditions

If you wish, you also may add extra conditions to the authentication query in addition to the user's e-mail and password. For example, we may verify that user is marked as not "moderated":

```php
if (Auth::attempt(['email' => $email, 'password' => $password, 'moderated' => 0])) {
    // The user is not moderated, and exists.
}
```

> In these examples, `email` is not a required option, it is merely used as an example. You should use whatever column name corresponds to a "username" in your database.

#### Accessing Specific Guard Instances

You may specify which guard instance you would like to utilize using the `guard` method on the `Auth` facade. This allows you to manage authentication for separate parts of your application using entirely separate authenticatable models or user tables.

The guard name passed to the `guard` method should correspond to one of the guards configured in your `auth.php` configuration file:

```php
if (Auth::guard('admin')->attempt($credentials)) {
    //
}
```

#### Logging Out

To log users out of your application, you may use the `logout` method on the `Auth` facade. This will clear the authentication information in the user's session:

```php
    Auth::logout();
```

### Remembering Users

If you would like to provide "remember me" functionality in your application, you may pass a boolean value as the second argument to the `attempt` method, which will keep the user authenticated indefinitely, or until they manually logout. Of course, your `users` table must include the string `remember_token` column, which will be used to store the "remember me" token.

```php
if (Auth::attempt(['email' => $email, 'password' => $password], $remember)) {
    // The user is being remembered...
}
```

> If you are using the built-in `AuthenticationController` that is shipped with **Rinvex Fort**, the proper logic to "remember" users is already implemented by the controller.

If you are "remembering" users, you may use the `viaRemember` method to determine if the user was authenticated using the "remember me" cookie:

```php
if (Auth::viaRemember()) {
    //
}
```

### Other Authentication Methods

#### Authenticate A User Instance

If you need to log an existing user instance into your application, you may call the `login` method with the user instance. The given object must be an implementation of the `Rinvex\Fort\Contracts\AuthenticatableContract` [contract](https://laravel.com/docs/5.3/contracts). Of course, the `Rinvex\Fort\Models\User` model included with **Rinvex Fort** already implements this interface:

```php
Auth::login($user);

// Login and "remember" the given user...
Auth::login($user, true);
```

Of course, you may specify the guard instance you would like to use:

```php
Auth::guard('admin')->login($user);
```

#### Authenticate A User By ID

To log a user into the application by their ID, you may use the `loginUsingId` method. This method simply accepts the primary key of the user you wish to authenticate:

```php
Auth::loginUsingId(1);

// Login and "remember" the given user...
Auth::loginUsingId(1, true);
```

#### Authenticate A User Once

You may use the `once` method to log a user into the application for a single request. No sessions or cookies will be utilized, which means this method may be helpful when building a stateless API:

```php
if (Auth::once($credentials)) {
    //
}
```

## HTTP Basic Authentication

[HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication) provides a quick way to authenticate users of your application without setting up a dedicated "login" page. To get started, attach the `auth.basic` [middleware](https://laravel.com/docs/5.3/middleware) to your route. The `auth.basic` middleware is included with the Laravel framework, so you do not need to define it:

```php
Route::get('profile', function() {
    // Only authenticated users may enter...
})->middleware('auth.basic');
```

Once the middleware has been attached to the route, you will automatically be prompted for credentials when accessing the route in your browser. By default, the `auth.basic` middleware will use the `email` column on the user record as the "username".

#### A Note On FastCGI

If you are using PHP FastCGI, HTTP Basic authentication may not work correctly out of the box. The following lines should be added to your `.htaccess` file:

```
RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

### Stateless HTTP Basic Authentication

You may also use HTTP Basic Authentication without setting a user identifier cookie in the session, which is particularly useful for API authentication. To do so, [define a middleware](https://laravel.com/docs/5.3/middleware) that calls the `onceBasic` method. If no response is returned by the `onceBasic` method, the request may be passed further into the application:

```php
<?php

namespace Illuminate\Auth\Middleware;

use Illuminate\Support\Facades\Auth;

class AuthenticateOnceWithBasicAuth
{
    /**
     * Handle an incoming request.
     *
     * @param  \Illuminate\Http\Request $request
     * @param  \Closure                 $next
     *
     * @return mixed
     */
    public function handle($request, $next)
    {
        return Auth::onceBasic() ?: $next($request);
    }
}
```

Next, [register the route middleware](https://laravel.com/docs/5.3/middleware#registering-middleware) and attach it to a route:

```php
Route::get('api/user', function() {
    // Only authenticated users may enter...
})->middleware('auth.basic.once');
```

## Adding Custom Guards

You may define your own authentication guards using the `extend` method on the `Auth` facade. You should place this call to `provider` within a [service provider](https://laravel.com/docs/5.3/providers). Since Laravel already ships with an `AuthServiceProvider`, we can place the code in that provider:

```php
<?php

namespace App\Providers;

use App\Services\Auth\JwtGuard;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AuthServiceProvider extends ServiceProvider
{
    /**
     * Register any application authentication / authorization services.
     *
     * @return void
     */
    public function boot()
    {
        $this->registerPolicies();

        Auth::extend('jwt', function ($app, $name, array $config) {
            // Return an instance of Rinvex\Fort\Contracts\GuardContract...

            return new JwtGuard(Auth::createUserProvider($config['provider']));
        });
    }
}
```

As you can see in the example above, the callback passed to the `extend` method should return an implementation of `Rinvex\Fort\Contracts\GuardContract`. This interface contains a few methods you will need to implement to define a custom guard. Once your custom guard has been defined, you may use the guard in the `guards` configuration of your `auth.php` configuration file:

```php
'guards' => [
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```


## Adding Custom User Providers

If you are not using a traditional relational database to store your users, you will need to extend **Rinvex Fort** with your own authentication user provider. We will use the `provider` method on the `Auth` facade to define a custom user provider:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Auth;
use App\Extensions\RiakUserProvider;
use Illuminate\Support\ServiceProvider;

class AuthServiceProvider extends ServiceProvider
{
    /**
     * Register any application authentication / authorization services.
     *
     * @return void
     */
    public function boot()
    {
        $this->registerPolicies();

        Auth::provider('riak', function ($app, array $config) {
            // Return an instance of Rinvex\Repository\Contracts\RepositoryContract...

            return new RiakUserProvider($app->make('riak.connection'));
        });
    }
}
```

After you have registered the provider using the `provider` method, you may switch to the new user provider in your `auth.php` configuration file. First, define a `provider` that uses your new driver:

```php
'providers' => [
    'users' => [
        'driver' => 'riak',
    ],
],
```

Finally, you may use this provider in your `guards` configuration:

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
],
```

### The User Provider Contract

The `Rinvex\Fort\Contracts\UserRepositoryContract` implementations are only responsible for fetching a `Rinvex\Fort\Contracts\AuthenticatableContract` implementation out of a persistent storage system, such as MySQL, Riak, etc. These two interfaces allow the **Rinvex Fort** authentication mechanisms to continue functioning regardless of how the user data is stored or what type of class is used to represent it.

Let's take a look at the `Rinvex\Fort\Contracts\UserRepositoryContract` interface:

```php
<?php

namespace Rinvex\Fort\Contracts;

use Rinvex\Repository\Contracts\CacheableContract;
use Rinvex\Repository\Contracts\RepositoryContract;

interface UserRepositoryContract extends RepositoryContract, CacheableContract
{
    public function findByEmail($email);

    public function findByUsername($username);

    public function findByToken($identifier, $token);

    public function findByCredentials(array $credentials);

    public function updateRememberToken(AuthenticatableContract $user, $token);

    public function validateCredentials(AuthenticatableContract $user, array $credentials);
}
```

The `UserRepositoryContract` interface extends [Rinvex Repository](https://github.com/rinvex/repository/wiki/Advanced#find)'s `Rinvex\Repository\Contracts\RepositoryContract` interface that defines basic CRUD functionality. The `find` function typically receives a key representing the user, such as an auto-incrementing ID from a MySQL database. The `AuthenticatableContract` implementation matching the ID should be retrieved and returned by the method.

The `findByEmail` function retrieves a user by their email address.

The `findByUsername` function retrieves a user by their username.

The `findByToken` function retrieves a user by their unique `$identifier` and "remember me" `$token`, stored in a field `remember_token`. As with the previous method, the `AuthenticatableContract` implementation should be returned.

The `updateRememberToken` method updates the `$user` field `remember_token` with the new `$token`. The new token can be either a fresh token, assigned on a successful "remember me" login attempt, or `null` when the user is logging out.

The `findByCredentials` method receives the array of credentials passed to the `Auth::attempt` method when attempting to sign into an application. The method should then "query" the underlying persistent storage for the user matching those credentials. Typically, this method will run a query with a "where" condition on `$credentials['username']`. The method should then return an implementation of `AuthenticatableContract`. **This method should not attempt to do any password validation or authentication.**

The `validateCredentials` method should compare the given `$user` with the `$credentials` to authenticate the user. For example, this method should probably use `Hash::check` to compare the value of `$user->getAuthPassword()` to the value of `$credentials['password']`. This method should return `true` or `false` indicating on whether the password is valid.

### The AuthenticatableContract Interface

Now that we have explored each of the methods on the `UserRepositoryContract`, let's take a look at the `AuthenticatableContract` interface. Remember, the provider should return implementations of this interface from the `find` and `findByCredentials` methods:

```php
<?php

namespace Rinvex\Fort\Contracts;

use Illuminate\Contracts\Auth\Authenticatable as BaseAuthenticatable;

interface AuthenticatableContract extends BaseAuthenticatable
{
    public function getTwoFactor();

    public function getEmailForTwoFactorAuth();

    public function getCountryCodeForTwoFactorAuth();

    public function getPhoneForTwoFactorAuth();

    public function getTwoFactorAttribute($options);

    public function setTwoFactorAttribute(array $options);
}
```

This interface is simple. The `getTwoFactor` method should return the Two-Factor options of the user and the `getEmailForTwoFactorAuth` method should return the email address used for Two-Factor authentication of the user. Just like the previous method, the `getCountryCodeForTwoFactorAuth` method should return the country code used for Two-Factor authentication, and the `getPhoneForTwoFactorAuth` method should return the phone number used for Two-Factor authentication. The last two methods of this contract are just an accessor & a mutator for the Two-Factor options field.


As you can see above, the `Authenticatable` contract extends the `Illuminate\Contracts\Auth\Authenticatable` contract, so let's give it a quick look:
```php
<?php

namespace Illuminate\Contracts\Auth;

interface Authenticatable
{
    public function getAuthIdentifierName();

    public function getAuthIdentifier();

    public function getAuthPassword();

    public function getRememberToken();

    public function setRememberToken($value);

    public function getRememberTokenName();
}
```

This interface is simple. The `getAuthIdentifierName` method should return the name of the "primary key" field of the user and the `getAuthIdentifier` method should return the "primary key" of the user. In a MySQL back-end, again, this would be the auto-incrementing primary key. The `getAuthPassword` should return the user's hashed password. This interface allows the authentication system to work with any User class, regardless of what ORM or storage abstraction layer you are using. By default, **Rinvex Fort** includes a `User` model class in the `vendor/rinvex/fort/src/Models` directory which implements this interface, so you may consult this class for an implementation example.


## Events

**Rinvex Fort** raises a variety of [events](https://laravel.com/docs/5.3/events) during the authentication process. You may attach listeners to these events in your `EventServiceProvider`:

```php
// Authentication events
$dispatcher->listen('rinvex.fort.auth.user', __CLASS__.'@authUser');
$dispatcher->listen('rinvex.fort.auth.login', __CLASS__.'@authLogin');
$dispatcher->listen('rinvex.fort.auth.failed', __CLASS__.'@authFailed');
$dispatcher->listen('rinvex.fort.auth.lockout', __CLASS__.'@authLockout');
$dispatcher->listen('rinvex.fort.auth.unverified', __CLASS__.'@authUnverified');
$dispatcher->listen('rinvex.fort.auth.unauthorized', __CLASS__.'@authUnauthorized');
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

// Two-Factor phone SMS events
$dispatcher->listen('rinvex.fort.twofactor.phone.sms.start', __CLASS__.'@twoFactorPhoneSmsStart');
$dispatcher->listen('rinvex.fort.twofactor.phone.sms.failed', __CLASS__.'@twoFactorPhoneSmsFailed');
$dispatcher->listen('rinvex.fort.twofactor.phone.sms.success', __CLASS__.'@twoFactorPhoneSmsSuccess');

// Two-Factor phone call events
$dispatcher->listen('rinvex.fort.twofactor.phone.call.start', __CLASS__.'@twoFactorPhoneCallStart');
$dispatcher->listen('rinvex.fort.twofactor.phone.call.failed', __CLASS__.'@twoFactorPhoneCallFailed');
$dispatcher->listen('rinvex.fort.twofactor.phone.call.success', __CLASS__.'@twoFactorPhoneCallSuccess');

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
$dispatcher->listen('rinvex.fort.password.reset.start', __CLASS__.'@passwordResetStart');
$dispatcher->listen('rinvex.fort.password.reset.success', __CLASS__.'@passwordResetSuccess');
$dispatcher->listen('rinvex.fort.password.forgot.start', __CLASS__.'@passwordForgotStart');
$dispatcher->listen('rinvex.fort.password.forgot.success', __CLASS__.'@passwordForgotSuccess');

// Email verification events
$dispatcher->listen('rinvex.fort.verification.email.verify.start', __CLASS__.'@verificationEmailVerifyStart');
$dispatcher->listen('rinvex.fort.verification.email.verify.success', __CLASS__.'@verificationEmailVerifySuccess');
$dispatcher->listen('rinvex.fort.verification.email.request.start', __CLASS__.'@verificationEmailRequestStart');
$dispatcher->listen('rinvex.fort.verification.email.request.success', __CLASS__.'@verificationEmailRequestSuccess');

// Ability events
$dispatcher->listen('rinvex.fort.ability.given', __CLASS__.'@abilityGiven');
$dispatcher->listen('rinvex.fort.ability.revoked', __CLASS__.'@abilityRevoked');

// Roles events
$dispatcher->listen('rinvex.fort.role.assigned', __CLASS__.'@roleAssigned');
$dispatcher->listen('rinvex.fort.role.removed', __CLASS__.'@roleRemoved');
$dispatcher->listen('rinvex.fort.role.creating', __CLASS__.'@roleCreating');
$dispatcher->listen('rinvex.fort.role.created', __CLASS__.'@roleCreated');
$dispatcher->listen('rinvex.fort.role.updating', __CLASS__.'@roleUpdating');
$dispatcher->listen('rinvex.fort.role.updated', __CLASS__.'@roleUpdated');
$dispatcher->listen('rinvex.fort.role.deleting', __CLASS__.'@roleDeleting');
$dispatcher->listen('rinvex.fort.role.deleted', __CLASS__.'@roleDeleted');

// Users events
$dispatcher->listen('rinvex.fort.user.creating', __CLASS__.'@userCreating');
$dispatcher->listen('rinvex.fort.user.created', __CLASS__.'@userCreated');
$dispatcher->listen('rinvex.fort.user.updating', __CLASS__.'@userUpdating');
$dispatcher->listen('rinvex.fort.user.updated', __CLASS__.'@userUpdated');
$dispatcher->listen('rinvex.fort.user.deleting', __CLASS__.'@userDeleting');
$dispatcher->listen('rinvex.fort.user.deleted', __CLASS__.'@userDeleted');

// Persistences events
$dispatcher->listen('rinvex.fort.persistence.creating', __CLASS__.'@persistenceCreating');
$dispatcher->listen('rinvex.fort.persistence.created', __CLASS__.'@persistenceCreated');
$dispatcher->listen('rinvex.fort.persistence.updating', __CLASS__.'@persistenceUpdating');
$dispatcher->listen('rinvex.fort.persistence.updated', __CLASS__.'@persistenceUpdated');
$dispatcher->listen('rinvex.fort.persistence.deleting', __CLASS__.'@persistenceDeleting');
$dispatcher->listen('rinvex.fort.persistence.deleted', __CLASS__.'@persistenceDeleted');
```
