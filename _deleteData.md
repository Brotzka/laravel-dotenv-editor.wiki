```php
$env = new DotenvEditor();

$env->deleteData([
    "NEWDB_CONNECTION",
    "NEWDB_HOST",
    "NEWDB_PORT",
    "NEWDB_DATABASE",
    "NEWDB_USERNAME",
    "NEWDB_PASSWORD",
]);

```