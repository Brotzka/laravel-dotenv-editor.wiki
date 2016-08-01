Return `true` if auto-backup is enabled. Otherwise it returns `false`.

    $env = new DotenvEditor();
    if(!$env->AutoBackupEnabled()){
        $env->setAutoBackup(true);
    }