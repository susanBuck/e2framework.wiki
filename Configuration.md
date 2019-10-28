# Configuration
App wide configurations are defined in `/config.php`.

To access config values, use `$app->config(key)`. The key is specified using dot notation.

For example, this invocation...

```php
$app->config('app.name');
```

...correlates to `['app']['name'];` as defined in the array in `/config.php`.