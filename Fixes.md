# Fixes

This class aims to solve some problems or weird errors, without having to spend hours searching for a solution.

```php
// Used in the examples below
$fixes = new \Nerbiz\Wordclass\Fixes();
```

## Fix error: 'Unable to locate WordPress plugin directory.'

This is usually solved by setting the filesystem method to 'direct', which can be done with `define('FS_METHOD', 'direct')` in your `wp-config.php` file. If that fails to solve the error, you can use this method, it uses the `filesystem_method` Wordpress filter.

```php
$fixes->cantLocatePluginDirectory();
```

## Fix error: TinyMCE dropdowns not visible

In some cases, like within a modal dialog of a page builder plugin, the dropdowns of TinyMCE don't show, because they're rendered behind something. This fix simply sets its z-index to 100, so you can see and use it.

```php
$fixes->hiddenEditorDropdowns();
```