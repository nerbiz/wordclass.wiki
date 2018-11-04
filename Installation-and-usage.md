# Installation and usage

## Installation

Include this project with [Composer](https://getcomposer.org). You can put it anywhere, but I suggest putting it in your theme directory.

```cli
composer require nerbiz/wordclass
```

## Usage

It is possible to manually create Wordclass objects, but a Factory is included in this package as well.

```php
// Manual
$init = new Nerbiz\Wordclass\Init();
$init->setPrefix('xx');

// Using the Factory
use Nerbiz\Wordclass\Factory as Wordclass;

Wordclass::make('Init')->setPrefix('xx');
```