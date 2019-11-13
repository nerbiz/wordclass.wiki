```php
// Used in the examples below
$init = new \Nerbiz\Wordclass\Init();
```

## Setting a global prefix

Many things in Wordclass use a prefix, like in option names or post type names. This is to prevent conflicts with existing Wordpress values, or plugins for example. The default prefix is 'nw' ('Nerbiz\Wordclass'), because 'wc' (Wordclass) would be ambiguous with WooCommerce.

```php
// Set the prefix
\Nerbiz\Wordclass\Init::setPrefix('pfx');

// Get the prefix
\Nerbiz\Wordclass\Init::getPrefix();

// Example usage, this will implicitly be registered as 'pfx_movie'
$moviePostType = new \Nerbiz\Wordclass\PostType('movie');
```

## Setting the vendor path and URI

The default value of the vendor directory path is a 'vendor' directory in your theme directory. Change this value, if the 'vendor' directory is located elsewhere, or has a different name.

```php
// Set the full path of the vendor directory
\Nerbiz\Wordclass\Init::setVendorPath('/path/to/vendor/dir/');

// Get the vendor path, optionally with an appended path
// '/path/to/vendor/dir/'
\Nerbiz\Wordclass\Init::getVendorPath();
// '/path/to/vendor/dir/appended/to/dir'
\Nerbiz\Wordclass\Init::getVendorPath('appended/to/dir');
```

The vendor URI methods are practically the same, instead they contain the URI of the vendor directory. As with the vendor path, the default value of the vendor directory path is a 'vendor' directory in your theme directory.

```php
// Set the URI of the vendor directory
\Nerbiz\Wordclass\Init::setVendorUri(
    'https://example.com/wp-content/themes/example/vendor'
);

// Get the vendor URI, optionally with an appended path
// 'https://example.com/wp-content/themes/example/vendor'
\Nerbiz\Wordclass\Init::getVendorUri();
// 'https://example.com/wp-content/themes/example/vendor/appended/to/dir'
\Nerbiz\Wordclass\Init::getVendorUri('appended/to/dir');
```

## Autoloading your own classes

`Init` features an autoloader for convenience, so it's easier to use your own classes.  
There is a 'relative' option, so for example, you have a class 'General' in 'classes/General.php'.  
With the relative option, the autoloader treats the 'classes' directory as your namespace, and without it, it would look for 'classes/YourNamespace/General.php'.

```php
// Set your namespace and the path to it
$init->autoload('YourNamespace', '/path/to/your/classes');

// Relative variant
$init->autoload('YourNamespace', '/path/to/your/classes', true);
```

## Defining some useful constants

`Init` can set some constants, if you need them. They use a prefix, so be sure to decide on that before calling this method. This will set the following constants, in this example using the default 'nw' prefix:

* `NW_THEME_PATH`: the full path to your theme directory.
* `NW_TEMPLATE_PATH`: same as `NW_THEME_PATH`, some people might prefer 'template' over 'theme'.
* `NW_STYLESHEET_PATH`: the full path to your stylesheet directory, useful for child themes.
* `NW_THEME_URI`: the URI of your theme directory.
* `NW_TEMPLATE_URI`: same as `NW_THEME_URI`, some people might prefer 'template' over 'theme'.
* `NW_STYLESHEET_URI`: the URI of your stylesheet directory, useful for child themes.

```php
$init->defineConstants();
```

## Loading translations

The default language in Wordclass is English, it features Dutch translations, and maybe more languages in the future. To load translations, call the following method:

```php
$init->loadTranslations();
```

## Setting the timezone

Use the `setTimezone()` method to set the timezone. The default value is the value set in the general Wordpress settings.

```php
// These calls do the same
$init->setTimezone();
$init->setTimezone('auto');

// Set an explicit timezone
$init->setTimezone('Europe/Amsterdam');
```

## Helper functions

To include some helper functions, call this method:

```php
$init->includeHelperFunctions();
```

The functions below are included. They don't add anything new, but are just wrappers for easier access to frequently used features. See [Helpers](https://github.com/nerbiz/wordclass/wiki/Helpers) and [Options](https://github.com/nerbiz/wordclass/wiki/Options) for more information.

```php
// Wrapper for Helpers::getImage()
nw_get_image();

// Wrapper for Helpers::getFeaturedImage()
nw_get_featured_image();

// Wrapper for Helpers::getOptionImage()
nw_get_option_image();

// Wrapper for Options::get()
nw_get_option();
```