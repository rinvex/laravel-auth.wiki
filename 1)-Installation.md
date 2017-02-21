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

5. **Optionally** seed your database with sample data:

    ```shell
    php artisan db:seed --class="\Rinvex\Fort\Seeds\DatabaseSeeder"
    ```

6. **Optionally** you can publish resources as needed:

    ```shell
    // Publish migration files
    php artisan vendor:publish --tag="migrations" --provider="Rinvex\Fort\Providers\FortServiceProvider"

    // Publish configuration files
    php artisan vendor:publish --tag="config" --provider="Rinvex\Fort\Providers\FortServiceProvider"

    // Publish view files
    php artisan vendor:publish --tag="views" --provider="Rinvex\Fort\Providers\FortServiceProvider"

    // Publish language files
    php artisan vendor:publish --tag="lang" --provider="Rinvex\Fort\Providers\FortServiceProvider"
    ```

7. Done!
