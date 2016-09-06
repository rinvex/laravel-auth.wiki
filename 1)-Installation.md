1. Install through `composer require rinvex/fort`
2. Open `app/Exceptions/Handler.php` and do the following:

    ```php
    // Replace this:
    if ($request->expectsJson()) {
        return response()->json(['error' => 'Unauthenticated.'], 401);
    }

    return redirect()->guest('login');
    
    // With this:
    return intend([
        'intended'   => route('rinvex.fort.auth.login'),
        'withErrors' => ['rinvex.fort.session.required' => Lang::get('rinvex.fort::message.auth.session.required')],
    ], 401);
    ```
    
    In the same file `app/Exceptions/Handler.php`:
    ```php
    // Search for the following line:
    return parent::render($request, $exception);
 
    // Add above it directly the following code:
    if ($exception instanceof \Rinvex\Fort\Exceptions\InvalidPersistenceException) {
        return intend([
            'intended'   => route('rinvex.fort.auth.login'),
            'withErrors' => ['rinvex.fort.session.expired' => Lang::get('rinvex.fort::message.auth.session.expired')],
        ], 401);
    }
    ```

2. Open `app/Http/Kernel.php` and do the following:

    ```php
    // Replace this:
    'auth' => \Illuminate\Auth\Middleware\Authenticate::class,
    
    // With this:
    'auth' => \Rinvex\Fort\Http\Middleware\Authenticate::class,
    ```

    In the same file `app/Http/Kernel.php`:
    ```php
    // Replace this:
    'guest' => \App\Http\Middleware\RedirectIfAuthenticated::class,
    
    // With this:
    'guest' => \Rinvex\Fort\Http\Middleware\RedirectIfAuthenticated::class,
    ```

    In the same file `app/Http/Kernel.php`:
    ```php
    // Add this to the end of '$routeMiddleware' array
    'abilities' => \Rinvex\Fort\Http\Middleware\Abilities::class,
    ```

3. Open `config/app.php` and add the following line to the end of `providers` array:

    ```php
    Rinvex\Fort\Providers\FortServiceProvider::class,
    ```

4. Execute migrations:

    ```shell
    php artisan migrate --path="vendor/rinvex/fort/database/migrations"
    ```

5. Optionally you can publish resources as needed:

    ```shell
    // Publish migration files
    php artisan vendor:publish --tag="migrations"

    // Publish configuration files
    php artisan vendor:publish --tag="config"

    // Publish view files
    php artisan vendor:publish --tag="views"

    // Publish language files
    php artisan vendor:publish --tag="lang"
    ```

6. Done!
    
    **If you can make installation simpler or avoid some steps, please send a PR.**
