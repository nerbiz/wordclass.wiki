```php
// Used in the examples below
$init = new \Nerbiz\Wordclass\Init();
```

## Setting a global prefix

Many things in Wordclass use a prefix, like in option names or post type names. This is to prevent conflicts with existing Wordpress values, or plugins for example. The default prefix is 'nw' ('Nerbiz\Wordclass').

```php
// Set the prefix
\Nerbiz\Wordclass\Init::setPrefix('pre');

// Get the prefix
\Nerbiz\Wordclass\Init::getPrefix();

// Example usage, this will implicitly be registered as 'pre_movie'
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

// Set the full path of the vendor directory
\Nerbiz\Wordclass\Init::setVendorPath('/path/to/vendor/dir/');
```

The vendor URI methods are practically the same, instead they contain the URI of the vendor directory. As with the vendor path, the default value of the vendor directory path is a 'vendor' directory in your theme directory.

```php
// Set the URI of the vendor directory
\Nerbiz\Wordclass\Init::setVendorPath('https://example.com/wp-content/themes/example/vendor');

// Get the vendor URI, optionally with an appended path
// 'https://example.com/wp-content/themes/example/vendor'
\Nerbiz\Wordclass\Init::getVendorPath();
// 'https://example.com/wp-content/themes/example/vendor/appended/to/dir'
\Nerbiz\Wordclass\Init::getVendorPath('appended/to/dir');
```