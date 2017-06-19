1. Install through `composer require rinvex/fort`

2. Open `config/app.php` and add the following lines to the end of `providers` array:

    ```php
    Rinvex\Fort\Providers\FortServiceProvider::class,
    Rinvex\Fort\Providers\FortDeferredServiceProvider::class,
    ```

3. Modify your **config/auth.php (providers.users.model)** to:
    ```php
    Rinvex\Fort\Models\User::class
    ```

4. Execute migrations:

    ```shell
    php artisan migrate --path="vendor/rinvex/fort/database/migrations"
    ```

5. **Mandatory** change your session driver to `database`, this package depends on db-stored sessions for session persistence management, and thus you must update your config. Supporting other drivers in the future is **not** planned, at least for now. In your `.env` file make sure you have the following line: `SESSION_DRIVER=database`

6. **Optionally** seed your database with sample data:

    > **WARNING:** This action will delete all current users/roles/abilities data every time it runs, before seeding the database (Can NOT be UNDONE!)

    ```shell
    php artisan db:seed --class="\Rinvex\Fort\Seeds\DatabaseSeeder"
    ```

7. **Want to get started fast?** Just run `php artisan make:auth` in a fresh Laravel application. Then, navigate your browser to `http://your-app.dev/auth/register` or any other URL that is assigned to your application. This command will take care of scaffolding your entire authentication system!

8. **Optionally** you can publish resources as needed:

    ```shell
    // Publish migration files
    php artisan vendor:publish --tag="migrations" --provider="Rinvex\Fort\Providers\FortServiceProvider"

    // Publish configuration files
    php artisan vendor:publish --tag="config" --provider="Rinvex\Fort\Providers\FortServiceProvider"

    // Publish language files
    php artisan vendor:publish --tag="lang" --provider="Rinvex\Fort\Providers\FortServiceProvider"
    ```
9. **Optionally** you can add extra layer of security and prevent browser cache for secured areas:

    This package ships with a middleware exactly for that purpose, to use it open your `App\Http\Kernel` class, and add the following line inside the `$routeMiddleware` array, then you can use that middleware on your routes and route groups:
    ```php
    'nohttpcache' => \Rinvex\Fort\Http\Middleware\NoHttpCache::class,
    ```

    > **Note:** This is recommended by **OWASP** in their guide of [**Testing for Logout and Browser Cache Management (OWASP-AT-007)**](https://www.owasp.org/index.php/Testing_for_Logout_and_Browser_Cache_Management_(OWASP-AT-007)). 

10. Done!

> **Note:** The following default files are no longer needed, and you can safely delete:
> - app/User.php
> - database/migrations/2014_10_12_000000_create_users_table.php
> - database/migrations/2014_10_12_100000_create_password_resets_table.php
