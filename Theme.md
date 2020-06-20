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

## Enabling HTML5 support

This is a Wordpress feature that enables HTML5 for search forms, comment forms, comment lists, gallery, and caption.

```php
$theme->enableHtml5Support();
```

## Adding menus

The `addMenus()` method is only slightly easier than using the `after_setup_theme` action and `register_nav_menus()` function. It takes an array of menu names and labels.

```php
$theme->addMenus([
    'primary' => 'Main menu',
    'footer' => 'Footer menu',
]);
```

## Removing the 'generator' meta tag

WordPress adds this meta tag to your &lt;head&gt; section:

`<meta name="generator" content="WordPress [version]" />`

This is a security issue, because it helps hackers to look for version-specific vulnerabilities. It is highly recommended to remove this meta tag, which can be easily done with this method:

```php
$theme->removeGeneratorMeta();
```
