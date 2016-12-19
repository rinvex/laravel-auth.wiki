- [Introduction](#introduction)
- [Gates](#gates)
    - [Writing Gates](#writing-gates)
    - [Authorizing Actions](#authorizing-actions-via-gates)
- [Abilities](#abilities)
    - [Creating Abilities](#creating-abilities)
    - [Granting and Revoking Abilities](#granting-and-revoking-abilities)
- [Roles](#roles)
    - [Creating Roles](#creating-roles)
    - [Assigning and Removing Roles](#assigning-and-removing-roles)
    - [Check Has Role](#check-has-role)
    - [Check Has Role via Blade](#check-has-role-via-blade)
- [Creating Policies](#creating-policies)
    - [Generating Policies](#generating-policies)
    - [Registering Policies](#registering-policies)
- [Writing Policies](#writing-policies)
    - [Policy Methods](#policy-methods)
    - [Methods Without Models](#methods-without-models)
    - [Policy Filters](#policy-filters)
- [Authorizing Actions Using Policies](#authorizing-actions-using-policies)
    - [Via The User Model](#via-the-user-model)
    - [Via Middleware](#via-middleware)
    - [Via Controller Helpers](#via-controller-helpers)
    - [Via Blade Templates](#via-blade-templates)

## Introduction

In addition to providing [authentication](https://github.com/rinvex/fort/wiki/4\)-Authentication) services out of the box, **Rinvex Fort** also provides a simple way to authorize user actions against a given resource. Like authentication, **Rinvex Fort**'s approach to authorization is simple, and there are two primary ways of authorizing actions: gates and policies, which is utilized to afford you with two convenient features: abilities and roles.

While Laravel doesn't provide the concept of user roles out of the box, **Rinvex Fort** adds this important dimension to the equation for a better user management system through a proper Role Based Access Control.

**Rinvex Fort** extends Laravel's gate to allow you to save abilities and roles in a database, and thus you get full benefit of using the intuitive and powerful Laravel authorization techniques while still having the luxury of saving your ACL dynamically in a database.

Think of gates and policies like routes and controllers. Gates provide a simple, Closure based approach to authorization while policies, like controllers, group their logic around a particular model or resource. We'll explore gates first and then examine policies.

You do not need to choose between exclusively using gates or exclusively using policies when building an application. Most applications will most likely contain a mixture of gates and policies, and that is perfectly fine! Gates are most applicable to actions which are not related to any model or resource, such as viewing an administrator dashboard. In contrast, policies should be used when you wish to authorize an action for a particular model or resource.

For more convenience, **Rinvex Fort** store roles, abilities, in addition to users in the database. built on top of Laravel's authorization layer utilizing gates and policies, so you can use the same methods and features, while maintaining the abilities and related stuff using the database dynamically.

Think of abilities as the defined permissions for certain gates, you can create new abilities and grant or revoke these abilities to or from resources. By default both users and roles can be granted abilities, and revoked from it granularly. Also think of roles as groups or containers of abilities, you can grant or revoke specific abilities to or from specific role, which could be later assigned to users.

So here's how it works, abilities are the core building block of the dynamic authorization layer, and it's made of gate definitions which is stored in the database for flexibility and dynamic management. These abilities could be granted or revoked from both users and roles by default. A user can be assigned to a specific role, and could be granted also specific individual abilities, and the most strict ability will take effect regardless it's attached to the assigned role, or directly to the user.

## Gates

### Writing Gates

Gates are Closures that determine if a user is authorized to perform a given action and are typically defined in the `App\Providers\AuthServiceProvider` class using the `Gate` facade. Gates always receive a user instance as their first argument, and may optionally receive additional arguments such as a relevant Eloquent model:

```php
/**
 * Register any authentication / authorization services.
 *
 * @return void
 */
public function boot()
{
    $this->registerPolicies();

    Gate::define('update-post', function ($user, $post) {
        return $user->id == $post->user_id;
    });
}
```

### Authorizing Actions

To authorize an action using gates, you should use the `allows` or `denies` methods. Note that you are not required to pass the currently authenticated user to these methods. Laravel will automatically take care of passing the user into the gate Closure:

```php
if (Gate::allows('update-post', $post)) {
    // The current user can update the post...
}

if (Gate::denies('update-post', $post)) {
    // The current user can't update the post...
}
```

If you would like to determine if a particular user is authorized to perform an action, you may use the `forUser` method on the `Gate` facade:

```php
if (Gate::forUser($user)->allows('update-post', $post)) {
    // The user can update the post...
}

if (Gate::forUser($user)->denies('update-post', $post)) {
    // The user can't update the post...
}
```

## Abilities

### Creating abilities

Abilities are easily managed, and you can apply any CRUD functionality on it as you wish. **Rinvex Fort** is shipped with all the required models, repositories, controllers, views, commands, and other stuff to make your development life easier. Here's an example for creating a new ability:

```php
$ability = [
    'action' => 'update',
    'resource' => 'items',
    'policy' => 'App\\Policies\\ItemPolicy@update',
    'title' => 'Can Update Existing Items'
];

app('rinvex.fort.ability')->create($ability);
```

And now the policy definition could be as simple as normal closures, here's an example:

```php
<?php

namespace App\Policies;

use Rinvex\Fort\Models\User;
use Illuminate\Auth\Access\HandlesAuthorization;

class ItemPolicy
{
    use HandlesAuthorization;

    /**
     * Determine whether the user can update items.
     *
     * @param string                   $ability
     * @param \Rinvex\Fort\Models\User $user
     *
     * @return bool
     */
    public function update($ability, User $user)
    {
        return $user->allAbilities->pluck('slug')->contains($ability);
    }
}
```

> **Note:** since **Rinvex Fort** utilizes the power of [**Rinvex Repository**](https://github.com/rinvex/repository/), you get all the it's awesome functionality out of the box. Check it out for further details.

### Granting and Revoking Abilities

```php
// Find role with ID: 1
$role = app('rinvex.fort.role')->find(1);

// Grant the role items update ability
$role->grantAbilityTo('update', 'items');

// Revoke items update ability from the role
$role->revokeAbilityTo('update', 'items');
```

Similarly you can grant or revoke abilities from users, the same way. Both roles and users use `\Rinvex\Fort\Traits\HasAbilities` trait. With very granular control, and high flexibility you can assign or revoke abilities to or from resources with ease. You even can use **`*`** wildcard to grant all abilities to a specific resource, like follows:

```php
$role->grantAbilityTo('*', 'items');
```

The role has now all abilities over that `items` resource, which means it can perform any kind of actions upon. Similarly you can grant specific ability for all resources, like follows:


```php
$role->grantAbilityTo('update', '*');
```

As you may have thought, the role in this case able to only perform update action to all resources without restrictions, but won't be able to create new ones or delete them.

## Roles

### Creating Roles

As easy as abilities, roles are easily managed too. **Rinvex Fort** already shipped with all the required models, repositories, controllers, views, commands, and other stuff to make your development life easier. Here's an example for creating a new role:

```php
$role = [
    'slug' => 'paid-customers',
    'title' => 'Paid Customers',
    'description' => 'Default role for paid customers.'
];

app('rinvex.fort.role')->create($role);
```

### Assigning and Removing Roles

```php
// Find user with ID: 1
$user = app('rinvex.fort.user')->find(1);

// Assign user to customers role
$user->assignRoles('paid-customers');

// Remove customers role from the user
$role = app('rinvex.fort.role')->find(1);
$user->removeRoles($role);
```

Role assigning or removing process is smart enough to distinguish the passed argument, you can pass role's slug as string, `Role` model object, array of slugs, or even a collection, it will determine what it is automatically and behave accordingly.

### Check Has Role

As follows you will see how to check if a user has roles:

```php
// Find user with ID: 1
$user = app('rinvex.fort.user')->find(1);

// Check if the user has customers role
$user->hasRole('paid-customers');

// Check if the user has customers role (Alias)
$user->hasAnyRole('paid-customers');

// Check if the user has all customers, and premium roles
$user->hasAllRoles(['paid-customers', 'premium']);
```

Both `hasRole` and `hasAllRoles` methods can accept variety of inputs, such as: 1) single role slug; 2) single role id; 3) single role model; 4) role collection; 5) array of role slugs; 6) array of role ids; **Rinvex Fort** is smart enough to recognize and deal with whatever inputs in these methods.

### Check Has Role via Blade

When writing Blade templates, you may wish to display a portion of the page only if the user has specific role. For example, you may wish to show an update form for blog posts only if the user can actually moderate or administer posts. In this situation, you may use the `@role`, `@hasrole`, `@hasanyrole`, and `@hasallroles` family of directives:

```blade
@role('administrator')
    <!-- The Current User Can Administer Posts -->
@endrole

@hasallroles(['writer', 'editor'])
    <!-- The Current User Can write and edit Posts -->
@endrole
```

> **Note:** `@role`, `@hasrole`, and `@hasanyrole` are all aliases for each others.

## Creating Policies

### Generating Policies

Policies are classes that organize authorization logic around a particular model or resource. For example, if your application is a blog, you may have a `Post` model and a corresponding `PostPolicy` to authorize user actions such as creating or updating posts.

You may generate a policy using the `make:policy` [artisan command](https://laravel.com/docs/5.3/artisan). The generated policy will be placed in the `app/Policies` directory. If this directory does not exist in your application, Laravel will create it for you:

```shell
php artisan make:policy PostPolicy
```

The `make:policy` command will generate an empty policy class. If you would like to generate a class with the basic "CRUD" policy methods already included in the class, you may specify a `--model` when executing the command:

```shell
php artisan make:policy PostPolicy --model=Post
```

> **Notes:** 
> - All policies are resolved via the Laravel [service container](https://laravel.com/docs/5.3/container), allowing you to type-hint any needed dependencies in the policy's constructor to have them automatically injected.
> - You don't have to write your own policies, since **Rinvex Fort** is shipped with the appropriate tools to make it an easy and dynamic process without the need to write any code or register any classes, but this feature explained here just in case you need to build custom complex logic around the authorization layer.

### Registering Policies

Once the policy exists, it needs to be registered. The `AuthServiceProvider` included with fresh Laravel applications contains a `policies` property which maps your Eloquent models to their corresponding policies. Registering a policy will instruct Laravel which policy to utilize when authorizing actions against a given model:

```php
<?php

namespace App\Providers;

use App\Post;
use App\Policies\PostPolicy;
use Illuminate\Support\Facades\Gate;
use Illuminate\Foundation\Support\Providers\AuthServiceProvider as ServiceProvider;

class AuthServiceProvider extends ServiceProvider
{
    /**
     * The policy mappings for the application.
     *
     * @var array
     */
    protected $policies = [
        Post::class => PostPolicy::class,
    ];

    /**
     * Register any application authentication / authorization services.
     *
     * @return void
     */
    public function boot()
    {
        $this->registerPolicies();

        //
    }
}
```

## Writing Policies

### Policy Methods

Once the policy has been registered, you may add methods for each action it authorizes. For example, let's define an `update` method on our `PostPolicy` which determines if a given `User` can update a given `Post` instance.

The `update` method will receive a `User` and a `Post` instance as its arguments, and should return `true` or `false` indicating whether the user is authorized to update the given `Post`. So, for this example, let's verify that the user's `id` matches the `user_id` on the post:

```php
<?php

namespace App\Policies;

use Rinvex\Fort\Models\User;
use Rinvex\Fort\Models\Post;

class PostPolicy
{
    /**
     * Determine if the given post can be updated by the user.
     *
     * @param  \App\User  $user
     * @param  \App\Post  $post
     * @return bool
     */
    public function update(User $user, Post $post)
    {
        return $user->id === $post->user_id;
    }
}
```

You may continue to define additional methods on the policy as needed for the various actions it authorizes. For example, you might define `view` or `delete` methods to authorize various `Post` actions, but remember you are free to give your policy methods any name you like.

> If you used the `--model` option when generating your policy via the Artisan console, it will already contain methods for the `view`, `create`, `update`, and `delete` actions.

### Methods Without Models

Some policy methods only receive the currently authenticated user and not an instance of the model they authorize. This situation is most common when authorizing `create` actions. For example, if you are creating a blog, you may wish to check if a user is authorized to create any posts at all.

When defining policy methods that will not receive a model instance, such as a `create` method, it will not receive a model instance. Instead, you should define the method as only expecting the authenticated user:

```php
/**
 * Determine if the given user can create posts.
 *
 * @param  \App\User  $user
 * @return bool
 */
public function create(User $user)
{
    //
}
```

> If you used the `--model` option when generating your policy, all of the relevant "CRUD" policy methods will already be defined on the generated policy.

### Policy Filters

For certain users, you may wish to authorize all actions within a given policy. To accomplish this, define a `before` method on the policy. The `before` method will be executed before any other methods on the policy, giving you an opportunity to authorize the action before the intended policy method is actually called. This feature is most commonly used for authorizing application administrators to perform any action:

```php
public function before($user, $ability)
{
    if ($user->isSuperAdmin()) {
        return true;
    }
}
```

If you would like to deny all authorizations for a user you should return `false` from the `before` method. If `null` is returned, the authorization will fall through to the policy method.

## Authorizing Actions Using Policies

### Via The User Model

The `User` model that is shipped with **Rinvex Fort** includes two helpful methods for authorizing actions: `can` and `cant`. The `can` method receives the action you wish to authorize and the relevant model. For example, let's determine if a user is authorized to update a given `Post` model:

```php
if ($user->can('update', $post)) {
    //
}
```

If a [policy is registered](#registering-policies) for the given model, the `can` method will automatically call the appropriate policy and return the boolean result. If no policy is registered for the model, the `can` method will attempt to call the Closure based Gate matching the given action name.

#### Actions That Don't Require Models

Remember, some actions like `create` may not require a model instance. In these situations, you may pass a class name to the `can` method. The class name will be used to determine which policy to use when authorizing the action:

```php
use App\Post;

if ($user->can('create', Post::class)) {
    // Executes the "create" method on the relevant policy...
}
```

### Via Middleware

**Rinvex Fort** includes a middleware that can authorize actions before the incoming request even reaches your routes or controllers. By default, the `Illuminate\Auth\Middleware\Authorize` middleware is assigned the `can` key in your `App\Http\Kernel` class. Let's explore an example of using the `can` middleware to authorize that a user can update a blog post:

```php
use App\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->middleware('can:update,post');
```

In this example, we're passing the `can` middleware two arguments. The first is the name of the action we wish to authorize and the second is the route parameter we wish to pass to the policy method. In this case, since we are using [implicit model binding](https://laravel.com/docs/5.3/routing#implicit-binding), a `Post` model will be passed to the policy method. If the user is not authorized to perform the given action, a HTTP response with a `403` status code will be generated by the middleware.

#### Actions That Don't Require Models

Again, some actions like `create` may not require a model instance. In these situations, you may pass a class name to the middleware. The class name will be used to determine which policy to use when authorizing the action:

```php
Route::post('/post', function () {
    // The current user may create posts...
})->middleware('can:create,App\Post');
```

### Via Controller Helpers

In addition to helpful methods provided to the `User` model, Laravel provides a helpful `authorize` method to any of your controllers which extend the `Rinvex\Fort\Http\Controllers\AuthorizedController` base class. Like the `can` method, this method accepts the name of the action you wish to authorize and the relevant model. If the action is not authorized, the `authorize` method will throw an `Rinvex\Fort\Exceptions\AuthorizationException`, which the default **Rinvex Fort** exception handler will convert to an HTTP response with a `403` status code:

```php
<?php

namespace App\Http\Controllers;

use App\Post;
use Illuminate\Http\Request;
use Rinvex\Fort\Http\Controllers\AuthorizedController;

class PostController extends AuthorizedController
{
    /**
     * Update the given blog post.
     *
     * @param  Request  $request
     * @param  Post  $post
     * @return Response
     */
    public function update(Request $request, Post $post)
    {
        $this->authorize('update', $post);

        // The current user can update the blog post...
    }
}
```

#### Actions That Don't Require Models

As previously discussed, some actions like `create` may not require a model instance. In these situations, you may pass a class name to the `authorize` method. The class name will be used to determine which policy to use when authorizing the action:

```php
/**
 * Create a new blog post.
 *
 * @param  Request  $request
 * @return Response
 */
public function create(Request $request)
{
    $this->authorize('create', Post::class);

    // The current user can create blog posts...
}
```

### Via Blade Templates

When writing Blade templates, you may wish to display a portion of the page only if the user is authorized to perform a given action. For example, you may wish to show an update form for a blog post only if the user can actually update the post. In this situation, you may use the `@can` and `@cannot` family of directives:

```blade
@can('update', $post)
    <!-- The Current User Can Update The Post -->
@elsecan('create', $post)
    <!-- The Current User Can Create New Post -->
@endcan

@cannot('update', $post)
    <!-- The Current User Can't Update The Post -->
@elsecannot('create', $post)
    <!-- The Current User Can't Create New Post -->
@endcannot
```

These directives are convenient shortcuts for writing `@if` and `@unless` statements. The `@can` and `@cannot` statements above respectively translate to the following statements:

```blade
@if (Auth::user()->can('update', $post))
    <!-- The Current User Can Update The Post -->
@endif

@unless (Auth::user()->can('update', $post))
    <!-- The Current User Can't Update The Post -->
@endunless
```

#### Actions That Don't Require Models

Like most of the other authorization methods, you may pass a class name to the `@can` and `@cannot` directives if the action does not require a model instance:

```blade
@can('create', Post::class)
    <!-- The Current User Can Create Posts -->
@endcan

@cannot('create', Post::class)
    <!-- The Current User Can't Create Posts -->
@endcannot
```
