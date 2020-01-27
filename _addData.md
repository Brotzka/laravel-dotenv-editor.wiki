```php
$env = new DotenvEditor();

$env->addData([
    "NEWDB_CONNECTION" => "$request->connection",
    "NEWDB_HOST" => "$request->host",
    "NEWDB_PORT" => "$request->port",
    "NEWDB_DATABASE" => "$request->database",
    "NEWDB_USERNAME" => "$request->username",
    "NEWDB_PASSWORD" => "$request->password",
]);
```