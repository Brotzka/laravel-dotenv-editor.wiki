## Update
If you had already installed version 1.x, you have to reinstall the package vie the require command. So the old version will be replaced with the new one.

## Installation

Install the package via the composer require command:

    composer require brotzka/laravel-dotenv-editor

Add the following line to your `config/app.php` providers:

    Brotzka\DotenvEditor\DotenvEditorServiceProvider::class,

Add the following line to your `config/app.php` aliases:

    'DotenvEditor' => Brotzka\DotenvEditor\DotenvEditorFacade::class,

Finally you have to publish the config file and view via:

    php artisan vendor:publish

After an Update, maybe you have to force publish:

    php artisan vendor:publish --force

Be careful, this will overwrite all your published files!

Now you can edit the config file and put in your values.