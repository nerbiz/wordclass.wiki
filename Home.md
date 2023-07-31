## Installation

Include this project with [Composer](https://getcomposer.org). You can put it anywhere, but I suggest putting it in your theme directory.

```cli
composer require nerbiz/wordclass
```

## Getting started

A global prefix is used for options, post types, IDs and more, to avoid naming conflicts. It is therefore strongly recommended to first set this prefix using the [Init class](https://github.com/nerbiz/wordclass/wiki/Init). Because if you change it later, there are still stored values using the old prefix. The default value is 'nw'.

```php
\Nerbiz\Wordclass\Init::setPrefix('xyz');
```

Apart from these wiki pages, there are [example files](https://github.com/nerbiz/wordclass/tree/master/example) available, the example `functions.php` provides a good overview of most Wordclass features.