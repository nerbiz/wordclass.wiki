This class is a multiton pattern, so it contains a collection of reusable objects or other values.

```php
// Used in the examples below
use \Nerbiz\Wordclass\Pool;
```

## Setting values in the pool

```php
Pool::set('test', new stdClass());
Pool::set('number', 8);
Pool::set('text', 'Hello World');
````

## Checking if the pool has a value

```php
Pool::has('test'); // true
Pool::has('tester'); // false
```

## Getting a value from the pool

```php
Pool::get('test');

// A fallback value is used, if the value doesn't exist.
// The default is null, but can be changed
Pool::get('tester'); // null
Pool::get('tester', 'fallback-value'); // 'fallback-value'
```

## Getting all the pool contents

```php
Pool::getAll();
```
