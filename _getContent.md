Returns the content of the given backup or the current .env.

```php
$env = new DotenvEditor();
$output = $env->getContent();

foreach ($data as $key => $value) {
  echo $key . '-' . $value
}
```