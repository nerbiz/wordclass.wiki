Use this class to set change media-related things.

## Creating a Media object

```php
$media = new \Nerbiz\Wordclass\Media();
```

## Setting the featured image size

You can set the size of featured images with `setFeaturedImageSize()`, the parameters are width, height and whether to crop the image (defaults to false).

```php
$media->setFeaturedImageSize(1024, 768, false);
```

## Adding an image size

To add an image size to Wordpress, use the `addImageSize()` method, which takes the name of the size (used in `wp_get_attachment_image_url()`, for instance), the name in the size chooser (when choosing a size from a dropdown in WordPress), the width, height and whether to crop the image (defaults to false).

```php
$media->addImageSize('card', 'Card', 500, 500, false);
```

## Adding upload support for file types

Some file types cannot be uploaded by default, because of security reasons, like SVG files. To allow uploading such files, use the `addUploadSupport()` method. It requires a name, and a mime-type.

```php
$media->addUploadSupport('svg', 'image/svg+xml');
```
