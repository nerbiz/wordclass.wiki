## Add CSS or JavaScript files

```php
use Nerbiz\Wordclass\Assets();

$assets = new Assets();

// Short way
$assets->addThemeCss('theme', 'dist/theme.css');

// More elaborate way, with usual WordPress options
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
