Use this class to easily add taxonomies.

Here is an example of registering a taxonomy for calendar items. Below that, every available method is explained in detail.

```php
// Shortened for brevity
$postType = (new \Nerbiz\Wordclass\PostType('calendar_item'));

$taxonomy = (new \Nerbiz\Wordclass\Taxonomy('event_type'))
    ->setSingularName('Event type')
    ->setPluralName('Event types')
    ->setPostTypes([$postType])
    ->setArguments([
        // Enable on Gutenberg edit page
        'show_in_rest' => true,
    ])
    ->register();
```

## Creating a Taxonomy object

The `Taxonomy` constructor takes only the ID of the taxonomy, which is automatically prefixed with the prefix set in [Init](https://github.com/nerbiz/wordclass/wiki/Init).

```php
// This example assumes that 'pfx' is the prefix

// The taxonomy will be registered as 'pfx_event_type'
$taxonomy = new \Nerbiz\Wordclass\Taxonomy('event_type');
```

## Setting the name

The name of the taxonomy is used in the admin menu and other places.

```php
// Set the singular and plural name of the post type
$taxonomy->setSingularName('Event type')
    ->setPluralName('Event types');
```