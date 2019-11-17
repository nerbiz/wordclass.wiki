Use this class to easily create post types.

Here is an example of registering a post type for calendar items. Below that, every available method is explained in detail.

```php
$postType = (new \Nerbiz\Wordclass\PostType('calendar_item'))
    ->setSingularName('Calendar item')
    ->setPluralName('Calendar items')
    ->setSupports(['title', 'editor', 'thumbnail'])
    ->setArguments([
        'public' => true,
        'publicly_queryable' => true,
        // Enable Gutenberg editor
        'show_in_rest' => true,
    ])
    ->register();
```

## Creating a PostType object

The `PostType` constructor takes only the ID of the post type, which is used in `get_posts()` and other places. This ID is automatically prefixed with the prefix set in [Init](https://github.com/nerbiz/wordclass/wiki/Init).

```php
// This example assumes that 'pfx' is the prefix

// The post type will be registered as 'pfx_calendar_item'
$postType = new \Nerbiz\Wordclass\PostType('calendar_item');
```

## Setting the name of the post type

The name of the post type is used in the admin menu and other places.

```php
// Set the singular and plural name of the post type
$postType->setSingularName('Calendar item')
    ->setPluralName('Calendar items');
```

## Setting the permastruct slug

The slug is used in the URL, for example: https://example.com/calendar-items/general-meeting, where 'calendar-items' is the permastruct slug. In case the slug is not set, it will be created from the plural name set with `setPluralName()`. In this example: 'Calendar items' becomes 'calendar-items'.

```php
$postType->setSlug('new-slug');
```

## Setting the post type description

You can set the description of the post type with `setDescription()`:

```php
$postType->setDescription('Upcoming events of our company');
```

## Setting the post type labels

By default, the labels are set automatically, using the singular and plural names of the post type, like 'Add new Calendar item' or 'All Calendar items'. You can change these values with `setLabels()`, they will be merged/replaced with the defaults.

Refer to the [full list of available labels](https://developer.wordpress.org/reference/functions/get_post_type_labels/) to decide which labels to edit.

```php
// Change 2 labels, the rest will be the default values
$postType->setLabels([
    'add_new' => 'Add a new one',
    'archives' => 'Calendar items overview',
]);
```

## Setting the supported features

This decides which features the post type supports, such as a featured image.
Refer to [the Wordpress developer page](https://developer.wordpress.org/reference/functions/add_post_type_support/) for more information on adding post type features. By default, Wordpress sets this to 'title' and 'editor'.

```php
$postType->setSupports(['title', 'editor', 'thumbnail']);
```

## Setting taxonomies for the post type

If you wish to attach one or more taxonomies to the post type, you can use `setTaxonomies()`. This method supports either a string or [Taxonomy](https://github.com/nerbiz/wordclass/wiki/Taxonomy) object, or an array of them.

```php
// Using a default Wordpress taxonomy
$postType->setTaxonomies('category');

// Using a Taxonomy object (shortened here for brevity)
$taxonomy = new \Nerbiz\Wordclass\Taxonomy('event_type');
$postType->setTaxonomies($taxonomy);
// Works the same as
$postType->setTaxonomies('pfx_event_type');

// Multiple taxonomies
$postType->setTaxonomies(['category', $taxonomy]);
```

## Setting arguments for the post type

A number of arguments are automatically set, based on what has been set with the above methods: 'label' (plural), 'labels', 'description', 'supports', 'taxonomies' and 'rewrite/slug' (only the slug of 'rewrite' is set).

If you would like to change some, or add others, use the `setArguments()` method, they will be merged/replaced with the defaults.

Refer to the [register_post_type() documentation](https://developer.wordpress.org/reference/functions/register_post_type/) for the full list of available arguments.

```php
$postType->setArguments([
    'public' => true,
    'rewrite' => [
        'slug' => 'new-slug',
        'with_front' => false,
    ],
    // Enable Gutenberg editor
    'show_in_rest' => true,
]);
```

## Registering the post type

When all the values have been set, use the `register()` method to register the post type.

```php
$postType->register();
```