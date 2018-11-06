# Fixes

This class aims to solve some problems or weird errors, without having to spend hours searching for a solution.

## Fix error: 'Unable to locate WordPress plugin directory.'

This is usually solved by setting the filesystem method to 'direct', which can be done with `define('FS_METHOD', 'direct')` in your `wp-config.php` file. If that fails, you can use this method, it uses the `filesystem_method` Wordpress filter.

```php
Factory::make('Fixes')->cantLocatePluginDirectory();
```