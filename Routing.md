# Routing
Routes are defined in `/routes.php`. 

```php
return [
    '/' => ['AppController', 'index'],
];
```

+ Key = Path, e.g. `/`, or `/contact`
+ Value = Array of [0] Controller name and [1] method name

