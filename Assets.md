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

## Removing the versions from asset URLs

WordPress adds its own version and plugin versions to asset URLs, for instance: `wp-embed.min.js?ver=5.6` and `plugin.min.js?ver=1.5.2`. Just like the 'generator' meta tag (see above), this is also a security issue. Use the method below to obscure those version numbers with a hash.

The cache-busting purpose of the `ver=` parameter still works, because the hash stays the same if the version stays the same. The version is just not visible anymore.

```sh
# Example for generating a salt, using the command line
php -r "echo base64_encode(openssl_random_pseudo_bytes(32)) . PHP_EOL;"
```

```php
// The method requires a salt for the hashing
$assets->hashVersionParameters('62Yvf/E0WB6RU1C2P5XZptpyIdTDleb69FIAO4TB9R4=');
```
