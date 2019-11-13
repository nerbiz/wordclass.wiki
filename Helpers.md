General helpers, to make frequent or complicated calls easier.

Helper functions exist for these methods, see [Helper functions](https://github.com/nerbiz/wordclass/wiki/Init#helper-functions) for more information.

```php
// Used in the examples below
$helpers = \Nerbiz\Wordclass\Helpers();
```

## Get an image as URL, array or <img> element

The `getImage()` method has 3 parameters for getting an image value:
* `int $imageId`: the ID of the image
* `string $sizeName`: the name of the image size (default is 'large')
* `string $returnType`: decide what type to return (default is 'url')
  * 'url' calls `wp_get_attachment_image_url()` internally
  * 'array' calls `wp_get_attachment_image_src()` internally
  * 'html' calls `wp_get_attachment_image()` internally

```php
// Get an image by ID, with default options
$helpers->getImage(35);

// Get the image with a different size (default is 'large')
$helpers->getImage(35, 'medium');

// Get a different return type (default is 'url')
$helpers->getImage(35, 'medium', 'array');
```

## Get a featured image

The `getFeaturedImage()` method is almost the same as `getImage()`, and calls `getImage()` internally. The difference is that the first parameter is `int $postId`, instead of `int $imageId`. That is the ID of the post to get the featured image of.

```php
// Get a featured image by post ID, with default options
$helpers->getFeaturedImage(45);

// Get the image with a different size (default is 'large')
$helpers->getFeaturedImage(45, 'medium');

// Get a different return type (default is 'url')
$helpers->getFeaturedImage(45, 'medium', 'array');
```

## Get an image from an option value

The `getOptionImage()` method is almost the same as `getImage()`, and calls `getImage()` internally. The difference is that the first parameter is `string $optionName`, instead of `int $imageId`. The option name is the name without the default prefix, which will be prepended internally.

```php
// Get a featured image by option name, with default options
$helpers->getOptionImage('default_image_id');

// Get the image with a different size (default is 'large')
$helpers->getOptionImage('default_image_id', 'medium');

// Get a different return type (default is 'url')
$helpers->getOptionImage('default_image_id', 'medium', 'array');
```