## Creating a slug from a string

This is used internally, but it may also be useful to you.

```php
// test-text
echo \Nerbiz\Wordclass\Utilities::createSlug('Test text');

// toto-je-priklad
echo \Nerbiz\Wordclass\Utilities::createSlug('TotO jE PříkLaD');
```