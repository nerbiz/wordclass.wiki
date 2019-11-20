## Creating a slug from a string

This is used internally here and there, but you may find some need for it as well.

```php
// test-text
echo \Nerbiz\Wordclass\Utilities::createSlug('Test text');

// toto-je-priklad
echo \Nerbiz\Wordclass\Utilities::createSlug('TotO jE PříkLaD');
```