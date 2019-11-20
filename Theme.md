Use this class to set general theme-related settings.

## Creating a Theme object

The Theme class doesn't have a constructor.

```php
$theme = new \Nerbiz\Wordclass\Theme();
```

## Enabling featured images

Enable featured images for one or more, or all post types.

```php
// Enable for all post types
$theme->enableFeaturedImages();

// Enable for 'post' and 'pfx_calendar_item' post types,
// assuming 'pfx' is the prefix set with Init
$postType = new \Nerbiz\Wordclass\PostType('calendar_item');
$theme->enableFeaturedImages(['post', $postType]);
```

## Setting the featured image size

You can set the size of featured images with `setFeaturedImageSize()`, the parameters are width, height and whether to crop the image (defaults to false).

```php
$theme->setFeaturedImageSize(1024, 768, false);
```

## Enabling HTML5 support

This is a Wordpress feature that enables HTML5 for search forms, comment forms, comment lists, gallery, and caption.

```php
$theme->enableHtml5Support();
```