Use this class to set change media-related things.

```php
// Used in the examples below
$media = new \Nerbiz\Wordclass\Media();
```

## Setting the featured image size

You can set the size of featured images with `setFeaturedImageSize()`, the parameters are width, height and whether to crop the image (defaults to false).

```php
$media->setFeaturedImageSize(1024, 768, false);
```

## Adding an image size

To add an image size to WordPress, use the `addImageSize()` method, which takes the name of the size (used in `wp_get_attachment_image_url()`, for instance), the name in the size chooser (when choosing a size from a dropdown in WordPress), the width, height and whether to crop the image (defaults to false).

```php
$media->addImageSize('card', 'Card', 500, 500, false);
```

## Adding upload support for SVG files

*Please note: SVG files can be a security risk, but this method doesn't protect against vulnerabilities.*

SVG files can't be uploaded by default, use this method to enable support for those files.

```php
$media->addSvgSupport();
```

## Adding upload support for other file types

Some file types cannot be uploaded by default. To allow uploading such files, use the `addUploadSupport()` method. It requires an extension, and a mime-type. BMP files are probably supported already, this example is just for illustrating.

```php
$media->addUploadSupport('bmp', 'image/bmp');
```

## Temporarily using a different host for media

When working locally on a website that exists online, you would usually have to download the entire uploads directory as well, in order to see the images and other media locally. The method below allows you to see remote media locally.

The WordPress constant 'WP_ENVIRONMENT_TYPE' is used by this method, so make sure you also define that constant. By default, it only works in 'local' and 'development' environments.

```php
// Only type the hostname, so no 'https://' in front of it
// Subdomains are also possible, like 'sub.example.com'
$media->temporaryHost('example.com');

// You can change the environments in which this method works
// In this example all environments are used, to show which environments are available
$media->temporaryHost('example.com', ['local', 'development', 'staging', 'production']);
```
