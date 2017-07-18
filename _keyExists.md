Checks, if the given key exists in the current .env. Returns `true` or `false` if it doesn't.

    $env = new DotenvEditor();
    if(!$env->keyExists("TESTKEY")) {
        $env->addData([
            'TESTKEY' => 'testvalue'
        ]);
    }