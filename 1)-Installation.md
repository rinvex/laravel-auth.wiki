1. Install through `composer require rinvex/fort`

2. Open `config/app.php` and add the following line to the end of `providers` array:

    ```php
    Rinvex\Fort\Providers\FortServiceProvider::class,
    ```

3. Execute migrations:

    ```shell
    php artisan migrate --path="vendor/rinvex/fort/database/migrations"
    ```

4. **Optionally** seed your database with sample data:

    ```shell
    php artisan db:seed --class="\Rinvex\Fort\Seeds\DatabaseSeeder"
    ```

5. **Optionally** you can publish resources as needed:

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
