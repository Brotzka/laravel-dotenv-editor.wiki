```php
$env = new DotenvEditor();

$env->addData([
    "NEWDB_CONNECTION" => "mysql",
    "NEWDB_HOST" => "127.0.0.1",
    "NEWDB_PORT" => "3306",
    "NEWDB_DATABASE" => "myDatabase",
    "NEWDB_USERNAME" => "user",
    "NEWDB_PASSWORD" => "password",
]);
```