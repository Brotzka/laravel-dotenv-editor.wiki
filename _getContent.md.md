```php
$env = new DotenvEditor();
$output = $env->getContent();

foreach ($data as $key => $value) {
  echo $key . '-' . $value
}
```