Sets the content of the given backup or the current .env.

```php
   $env = new DotenvEditor();

   // Changes the value of the Database name and username
   $env->changeEnv([
       'DB_DATABASE'   => 'laravel-news',
       'DB_USERNAME'   => 'diaafares',
   ]);
```