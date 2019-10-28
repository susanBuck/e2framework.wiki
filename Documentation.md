

## Installation
```bash
$ 
```

Create a `.env` file:

```bash
$ cp .env.example .env
```

Configure your web server to point to the `public` directory.

The `index.php` in this directory serves as the front controller for all HTTP requests entering your application.




## Routing
Routes are defined in `/routes.php`. 

```php
return [
    '/' => ['AppController', 'index'],
];
```

+ Key = Path, e.g. `/`, or `/contact`
+ Value = Array of [0] Controller name and [1] method name


## Controllers

Controllers live in `/app/Controllers`.

Every controller should extend the class `Controller` which provides access to `$this->app` within the controller.

## Views
By default, all view files are stored/retrieved from `/views` and should end with a `.blade.php` extension.

Views can use the Blade templating language, as described below.

Views can be returned from controllers following this pattern:

```php
return $this->app->view('viewName', $dataArray);
```

When the view is built, the `$dataArray` will automatically be broken into variables that will be available for use in the view.


## Blade

Blade is a templating language designed to provide common display-related PHP functionality in view files, using a much terser syntax.

Expression can be output using double curly brackets, e.g. :

```
Hello {{ $firstName }}
```

Blade utilizes *directives*, which all start with a `@`.

__@foreach directive__
```php
@foreach($students as $student)
    Student # {{ $student->id }}
@endforeach
```

___@if/@else/@elseif directives__
```php
@if($winner)
    Congratulations, you won!
@endif
```

### Templates
Blade uses a templating system where child templates extend parent templates.

A parent template typically contains the overarching page structure, and it inserts content into that structure using the `@yields` directive. 

Example of a parent template (`/views/templates/master.blade.php`):
```php
<!doctype html>
<html lang='en'>
<head>
	<title>@yield('title', 'Default title')</title>
	<meta charset='utf-8'>
</head>
<body>

    <header>
    @yield('header')
    </header>

    <main>
	@yield('content')
    </main>
	
    <footer>
    @yield('footer')
    </footer>

</body>
</html>
```

A child template could extend this parent template using the `@extends` directive. The content to be yielded into the parent template is defined using the `@section` directive.


Example of a parent template (`/views/index.blade.php`):
```php
@extends('templates.master')

@section('title')
    Welcome!
@stop

@section('content')
    
    <h2>Welcome!</h2>

    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus in pulvinar libero. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>

@endsection

## Configuration
App wide configurations are defined in `/config.php`.

To access config values, use `$app->config(key)`. The key is specified using dot notation.

For example, this invocation...

```php
$app->config('app.name');
```

...correlates to `['app']['name'];` as defined in the array in `/config.php`.


## Environments
Environment specific configurations are defined in `/.env` and accessible via `$app->env('key', 'default')`.

Example:
```
$app->env('APP_URL', 'http://localhost');
```


## Global dump helpers
This framework use s[Symfony’s debug component](https://symfony.com/doc/current/components/debug.html) which makes global helpers `dump` and `dd` available to quickly output debug data to the page.

```php
dump(['a','b','c', ['x','y','z']]);
dd(['a','b','c', ['x','y','z']]);
```