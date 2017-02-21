**Rinvex Fort** raises a variety of [events](https://laravel.com/docs/5.3/events) during the authentication process. You may attach listeners to these events in your `EventServiceProvider`:

- \Illuminate\Auth\Events\Attempting::class
- \Illuminate\Auth\Events\Authenticated::class
- \Illuminate\Auth\Events\Failed::class
- \Illuminate\Auth\Events\Lockout::class
- \Illuminate\Auth\Events\Login::class
- \Illuminate\Auth\Events\Logout::class
- \Illuminate\Auth\Events\Registered::class
- rinvex.fort.auth.unverified
- rinvex.fort.twofactor.required
- rinvex.fort.register.start
- rinvex.fort.register.success
- rinvex.fort.register.social.start
- rinvex.fort.register.social.success
- rinvex.fort.emailverification.start
- rinvex.fort.emailverification.success

Additionally, **Ability**, **Role**, and **User** models fire several [Eloquent Events](https://laravel.com/docs/5.4/eloquent#events), allowing you to hook into the following points in a model's lifecycle: `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`,  `restoring`, `restored`, `validating`, `validated`. 

Also for **Ability** there's few more events: `attaching`, `attached`, `detaching`, `detached`, while **Role** model it has additional events as well: `attaching`, `attached`, `syncing`, `synced`, `detaching`, `detached`.