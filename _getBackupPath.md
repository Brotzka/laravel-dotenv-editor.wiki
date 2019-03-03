This function returns the current set backup directory for your .env-backups.

```php
$env = new DotenvEditor();
echo $env->getBackupPath();
```

Returns: "/path/to/your/backup/folder/"