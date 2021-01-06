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

## Setting the permastruct slug

The slug is used in the URL, for example: https://example.com/event-types, where 'event-types' is the permastruct slug. In case the slug is not set, it will be created from the plural name set with `setPluralName()`. In this example: 'Event types' becomes 'event-types'.

```php
$taxonomy->setSlug('new-slug');
```

## Setting the description

You can set the description of the taxonomy with `setDescription()`:

```php
$taxonomy->setDescription('Types of upcoming events of our company');
```

## Setting the labels

By default, the labels are set automatically, using the singular and plural names of the taxonomy, like 'Add new Event type' or 'All Event types'. You can change these values with `setLabels()`, they will be merged/replaced with the defaults.

Refer to the [full list of available labels](https://developer.wordpress.org/reference/functions/get_taxonomy_labels/) to decide which labels to edit.

```php
// Change 2 labels, the rest will be the default values
$taxonomy->setLabels([
    'add_new' => 'Add a new one',
    'archives' => 'Event types overview',
]);
```

## Setting post types that have this taxonomy

If you wish to attach one or more post type to the taxonomy, you can use `setPostTypes()`, using an array of strings and/or [PostType](https://github.com/nerbiz/wordclass/wiki/PostType) objects.

```php
// Using a default WordPress post type
$taxonomy->setPostTypes(['post']);

// Using a PostType object (shortened here for brevity)
$postType = new \Nerbiz\Wordclass\PostType('calender_item');
$taxonomy->setPostTypes([$postName]);
// Works the same as
$taxonomy->setPostTypes(['pfx_calendar_item']);

// Multiple taxonomies
$postType->setPostTypes(['post', $postType]);
```

## Setting arguments

A number of arguments are automatically set, based on what has been set with the above methods: 'label' (plural), 'labels', 'description' and 'rewrite/slug' (only the slug of 'rewrite' is set).

If you would like to change some, or add others, use the `setArguments()` method, they will be merged/replaced with the defaults.

Refer to the [register_taxonomy() documentation](https://developer.wordpress.org/reference/functions/register_taxonomy/) for the full list of available arguments.

```php
$taxonomy->setArguments([
    'public' => true,
    'rewrite' => [
        'slug' => 'new-slug',
        'with_front' => false,
    ],
    // Enable on Gutenberg edit page
    'show_in_rest' => true,
]);
```

## Registering

When all the values have been set, use the `register()` method to register the taxonomy.

```php
$taxonomy->register();
```