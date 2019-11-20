This class makes it easy to get asset URLs using a [Webpack](https://webpack.js.org/) manifest, if you use that in your theme.

## Reading a manifest file

Use the static `readManifest()` method to get the contents of a Webpack manifest file. The path defaults to a 'manifest.json' file in a 'dist' directory of your theme. You can change this path, by passing it as an argument.

```php
// Read from the default location
\Nerbiz\Wordclass\Webpack::readManifest();

// Read from a custom location
\Nerbiz\Wordclass\Webpack::readManifest(
    get_stylesheet_directory() . '/assets/compiled/manifest.json'
);
```

## Getting an asset URL

Use the static `getAssetUrl()` method to get the URL of a compiled asset file.

```php
\Nerbiz\Wordclass\Webpack::getAssetUrl('theme.css');
```

This works well with [Assets](https://github.com/nerbiz/wordclass/wiki/Assets):

```php
use \Nerbiz\Wordclass\Webpack;

(new \Nerbiz\Wordclass\Assets())
    ->addThemeCss('theme-css', Webpack::getAssetUrl('theme.css'))
    ->addThemeJs('theme-js', Webpack::getAssetUrl('theme.js'))
    ->addAdminCss('admin-css', Webpack::getAssetUrl('admin.css'))
    ->addAdminJs('admin-js', Webpack::getAssetUrl('admin.js'))
```