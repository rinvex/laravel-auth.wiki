1. Install through `composer require rinvex/fort`

2. Open `config/app.php` and add the following line to the end of `providers` array:

    ```php
    Rinvex\Fort\Providers\FortServiceProvider::class,
    ```

3. Execute migrations:

    ```shell
    php artisan migrate
    ```

4.**Optionally** you can publish resources as needed:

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

5. Done!
    
    **If you can make installation simpler or avoid some steps, please send a PR.**
