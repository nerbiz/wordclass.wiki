# Assets
```Nerbiz\Wordclass\Assets```

## Add CSS or JavaScript files

There are several methods for adding assets, to either your theme, admin pages or the login page.  
The short way is to add handle:URI pairs, but instead of providing just the URI, the usual Wordpress options are also supported.

```php
Factory::make('Assets')
    ->addThemeCss([
        // Short way
        'theme'   => 'dist/theme.css',
        // More elaborate way
        'another' => [
            'uri'   => 'dist/another.css',
            'deps'  => [],
            'ver'   => false,
            'media' => 'all',
        ],
    ])
    ->addThemeJs([
        'theme'   => 'dist/theme.js',
        'another' => [
            'uri'    => 'dist/another.css',
            'deps'   => [],
            'ver'    => false,
            // This is the only different thing from CSS
            'footer' => true,
        ],
    ]);

    /*
    Add to admin pages:
    ->addAdminCss()
    ->addAdminJs()

    Add to the login page:
    ->addLoginCss()
    ->addLoginJs()
    */
```

## Set / replace jQuery

By default, you can include jQuery with the 'jquery' handle provided by Wordpress: `wp_enqueue_script('jquery');`. At the time of this writing, the version used by Wordpress is 1.12.4, and the most recent is 3.3.1.  
If you would like to decide which version to include, and/or replacing the version that is included already, you can use `jQueryVersion()`. It deregisters the 'jquery' handle, and replaces it with a custom one.

This is for the front-end only, the jQuery version in wp-admin is unchanged.

```php
// To remove jQuery
Factory::make('Assets')->removeJquery();

// To set / replace the jQuery version
Factory::make('Assets')->jQueryVersion('3.3.1');
```