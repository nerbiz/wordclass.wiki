```php
// Used in the examples below
$assets = new \Nerbiz\Wordclass\Assets();
```

## Add CSS or JavaScript files

There are several methods for adding assets, to either your theme, admin pages or the login page.  
The short way is to add handle:URI pairs, but instead of providing just the URI, the usual WordPress options are also supported.

```php
// Short way
$assets->addThemeCss('theme', 'dist/theme.css');

// More elaborate way
$assets->addThemeCss('another', [
    'uri'   => 'dist/another.css',
    'deps'  => [],
    'ver'   => false,
    'media' => 'all',
]);

$assets->addThemeJs('theme', 'dist/theme.js');
$assets->addThemeJs('another', [
    'uri'    => 'dist/another.css',
    'deps'   => [],
    'ver'    => false,
    // This is the only different thing from CSS
    'footer' => true,
]);


// Add to admin pages
$assets->addAdminCss(...);
$assets->addAdminJs(...);

// Add to the login page
$assets->addLoginCss(...);
$assets->addLoginJs(...);
```
