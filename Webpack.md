This class makes it easy to get asset URLs using a [Webpack](https://webpack.js.org/) manifest, if you use that in your theme.

## Reading a manifest file

Use the `readManifest()` method to get the contents of a Webpack manifest file. The path defaults to a 'manifest.json' file in the 'dist' directory of your theme. You can change this path, by passing it as an argument.

```php
$webpack = new \Nerbiz\Wordclass\Webpack();

// Read from the default location
$webpack->readManifest();

// Read from a custom location
$webpack->readManifest(
    get_stylesheet_directory() . '/assets/compiled/manifest.json'
);
```

## Getting an asset URL

Use the `getAssetUrl()` method to get the URL of a compiled asset file.

```php
$webpack::getAssetUrl('theme.css');
```

This works well with [Assets](https://github.com/nerbiz/wordclass/wiki/Assets):

```php
(new Assets())
    ->addThemeCss('theme-css', $webpack::getAssetUrl('theme.css'))
    ->addThemeJs('theme-js', $webpack::getAssetUrl('theme.js'))
    ->addAdminCss('admin-css', $webpack::getAssetUrl('admin.css'))
    ->addAdminJs('admin-js', $webpack::getAssetUrl('admin.js'))
```