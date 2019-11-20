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

## Adding an image size

To add an image size to Wordpress, use the `addImageSize()` method, which takes the name of the size (used in `wp_get_attachment_image_url()`, for instance), the name in the size chooser (when choosing a size from a dropdown in Wordpress), the width, height and whether to crop the image (defaults to false).

```php
$theme->addImageSize('card', 'Card', 500, 500, false);
```

## Adding menus

The `addMenus()` method is only slightly easier than using the `after_setup_theme` action and `register_nav_menus()` function. It takes an array of menu names and labels.

```php
$theme->addMenus([
    'primary' => 'Main menu',
    'footer' => 'Footer menu',
]);
```

## Setting automatic page titles

Wordpress has a feature of making its own `<title>` tags, and the method `automaticTitles()` enables that. Please note that when using this, you can't have your own `<title>` tag in `<head>`, and can't use the `wp_title()` function.

```php
$theme->automaticTitle();
```