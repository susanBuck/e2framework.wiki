# Blade

Blade is a templating language designed to provide common display-related PHP functionality in view files, using a much terser syntax.

## Basic output
Expression can be output using double curly brackets, e.g. :

```
Hello {{ $firstName }}
```

## Directives / control structures
Blade utilizes *directives*, which all start with a `@`.

Directives are available for common control structures.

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

## Templates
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


Example of a child template (`/views/index.blade.php`):
```php
@extends('templates.master')

@section('title')
    Welcome!
@stop

@section('content')
    
    <h2>Welcome!</h2>

    <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus in pulvinar libero. Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>

@endsection
```