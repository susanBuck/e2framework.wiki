# Environments
Environment specific configurations are defined in `/.env` and accessible via `$app->env('key', 'default')`.

Example:
```
$app->env('APP_URL', 'http://localhost');
```