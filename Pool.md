This class is a multiton pattern, so it contains a collection of reusable objects or other values.

```php
// Put a value in the pool
\Nerbiz\Wordclass\Pool::set('test', new stdClass());

// Get a value from the pool
\Nerbiz\Wordclass\Pool::get('test');

// Check if the pool contains a certain value
\Nerbiz\Wordclass\Pool::has('test'); // true
\Nerbiz\Wordclass\Pool::has('tester'); // false
```