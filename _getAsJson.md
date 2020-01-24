Returns the given .env as JSON array containing all entries as object with key and value

```php 
$env = new DotenvEditor(); 
echo $env->envAsJson($this->getContent());
```