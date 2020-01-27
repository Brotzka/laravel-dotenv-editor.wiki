```php
$env = new DotenvEditor();
$env->setAutoBackup(true);
try {
    $env->deleteData([
        "NEWDB_CONNECTION",
        "NEWDB_HOST",
        "NEWDB_PORT",
        "NEWDB_DATABASE",
        "NEWDB_USERNAME",
        "NEWDB_PASSWORD",
    ]);

    return response(['status' => true]);
} catch (DotEnvException $e) {
    return response($e->getMessage(), 500);
}
```