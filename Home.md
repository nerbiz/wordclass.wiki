## Installation

Include this project with [Composer](https://getcomposer.org). You can put it anywhere, but I suggest putting it in your theme directory.

```cli
composer require nerbiz/wordclass
```

## Fluent interface

All methods, except getters, return the instance itself, so you can use fluent calls, like the following:

```php
(new \Nerbiz\Wordclass\Assets())->jQueryVersion('3.5.1')
    ->addThemeCss('theme', 'dist/theme.css')
    ->addThemeJs('theme', 'dist/theme.js');
```