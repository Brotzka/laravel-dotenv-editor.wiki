Set a new custom backup directory. Throws a InvalidPathException if something is wrong with the path.

```php
    $env = new DotenvEditor();
    try{
        $env->setBackupPath("Path/to/your/directory/");
    }catch(InvalidPathException $e){
        echo $e->getMessage();
    }
```
Take note that it is very important to finish the path with a `/`. Otherwise there could be errors.