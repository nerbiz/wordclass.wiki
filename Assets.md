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

## Remove / replace jQuery

By default, you can include jQuery with the 'jquery' handle provided by WordPress: `wp_enqueue_script('jquery');`. At the time of writing, the version used by WordPress is 1.12.4, and the most recent is 3.5.1.  
If you would like to decide which version to include, and/or replace the version that is included already, you can use `jQueryVersion()`. It deregisters the 'jquery' handle, and replaces it with a custom one.

This is for the front-end only, the jQuery version in wp-admin and the login page is unchanged.

```php
// Remove jQuery
$assets->removeJquery();

// Use a different jQuery version, instead of the default
$assets->jQueryVersion('3.5.1');
```

## Removing the versions from asset URLs

WordPress adds its own version and plugin versions to asset URLs, for instance: `wp-embed.min.js?ver=5.6` and `plugin.min.js?ver=1.5.2`. Just like the 'generator' meta tag (see above), this is also a security issue. Use the method below to obscure those version numbers with a hash.

The cache-busting purpose of the `ver=` parameter still works, because the hash stays the same if the version stays the same. The version is just not visible anymore.

```php
// The method requires a salt for the hashing
$assets->hashVersionParameters('your-salt-string');
```

```cli
// Example for generating a salt, using the command line
php -r "echo base64_encode(openssl_random_pseudo_bytes(32)) . PHP_EOL;"
```