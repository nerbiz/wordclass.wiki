```php
// Used in the examples below
$init = new \Nerbiz\Wordclass\Init();
```

## Set a global prefix

Many things in Wordclass use a prefix, like in option names or post type names. This is to prevent conflicts with existing Wordpress values, or plugins for example.

```php
// Set the prefix
\Nerbiz\Wordclass\Init::setPrefix('pre');

// Get the prefix
\Nerbiz\Wordclass\Init::getPrefix();

// Example usage, this will implicitly be registered as 'pre_movie'
$moviePostType = new \Nerbiz\Wordclass\PostType('movie');
```