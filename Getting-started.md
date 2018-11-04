# Getting Started

## Setting the global prefix

Deciding which prefix you want to use should be the first thing you do, because it is used in many places. The default is 'nw' (for Nerbiz\Wordclass), because 'wc' (for Wordclass) is ambiguous with WooCommerce. A hyphen or underscore is added where needed, so you don't have to include it in the prefix.

```php
use Nerbiz\Wordclass\Factory as Wordclass;

Wordclass::make('Init')->setPrefix('xx');
```

## Autoloading your own classes

`Init` features an autoloader for convenience, so it's easier to use your own classes.  
There is a 'relative' option, so for example, you have a class 'General' in 'classes/General.php'.  
With the relative option, the autoloader treats the 'classes' directory as your namespace, and without it, it would look for 'classes/YourNamespace/General.php'.

```php
use Nerbiz\Wordclass\Factory as Wordclass;

// Set your namespace and the path to it
Wordclass::make('Init')->autoload('YourNamespace', '/path/to/your/classes');

// Relative variant
Wordclass::make('Init')->autoload('YourNamespace', '/path/to/your/classes', true);
```

## Defining some useful constants

`Init` can set some constants, if you need them. They use a prefix, so be sure to decide on that before calling this method. This will set the following constants:

* `NW_THEME_PATH`: the full path to your theme directory.
* `NW_TEMPLATE_PATH`: same as `NW_THEME_PATH`, some people might prefer 'template' over 'theme'.
* `NW_STYLESHEET_PATH`: the full path to your stylesheet directory, useful for child themes.
* `NW_THEME_URI`: the URI of your theme directory.
* `NW_TEMPLATE_URI`: same as `NW_THEME_URI`, some people might prefer 'template' over 'theme'.
* `NW_STYLESHEET_URI`: the URI of your stylesheet directory, useful for child themes.

```php
use Nerbiz\Wordclass\Factory as Wordclass;

Wordclass::make('Init')->defineConstants();
```