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