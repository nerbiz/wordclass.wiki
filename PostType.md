Use this class to easily create post types.

Every method is explained below, and a full example is shown at the bottom.

## Creating a PostType object

The `PostType` constructor takes only the ID of the post type, which is used in `get_posts()` and other places. This ID is automatically prefixed with the prefix set in [Init](https://github.com/nerbiz/wordclass/wiki/Init).

```php
// This example assumes that 'pfx' is the prefix

// The post type will be registered as 'pfx_calendar_item'
$postType = new PostType('calendar_item');
```

## Setting the name of the post type

The name of the post type is used in the admin menu and other places.

```php
// Set the singular and plural name of the post type
$postType->setSingularName('Calendar item')
    ->setPluralName('Calendar items');
```

## Setting the post type parent slug

The slug is used in the URL, for example: https://example.com/calendar-items/general-meeting, where 'calendar-items' is the parent slug. In case the slug is not set, it will be created from the plural name set with `setPluralName()`. In this example: 'Calendar items' becomes 'calendar-items'.

```php
$postType->setSlug('parent-slug');
```

## Setting the post type description

You can set the description of the post type with `setDescription()`:

```php
$postType->setDescription('Upcoming events of our company');
```