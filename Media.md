Use this class to set change media-related things.

## Creating a Media object

```php
$media = new \Nerbiz\Wordclass\Media();
```

## Setting the featured image size

You can set the size of featured images with `setFeaturedImageSize()`, the parameters are width, height and whether to crop the image (defaults to false).

```php
$theme->setFeaturedImageSize(1024, 768, false);
```

## Adding an image size

To add an image size to Wordpress, use the `addImageSize()` method, which takes the name of the size (used in `wp_get_attachment_image_url()`, for instance), the name in the size chooser (when choosing a size from a dropdown in Wordpress), the width, height and whether to crop the image (defaults to false).

```php
$theme->addImageSize('card', 'Card', 500, 500, false);
```