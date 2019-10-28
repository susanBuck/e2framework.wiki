# Global helpers

## Debug
This framework uses [Symfony’s debug component](https://symfony.com/doc/current/components/debug.html) which makes global helpers `dump` and `dd` available to quickly output debug data to the page.

```php
dump(['a','b','c', ['x','y','z']]);
dd(['a','b','c', ['x','y','z']]);
```