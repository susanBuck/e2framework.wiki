# Views
By default, all view files are stored/retrieved from `/views` and should end with a `.blade.php` extension.

Views can use the Blade templating language, as described below.

Views can be returned from controllers following this pattern:

```php
return $this->app->view('viewName', $dataArray);
```

When the view is built, the `$dataArray` will automatically be broken into variables that will be available for use in the view.
