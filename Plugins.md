Use this class to require or recommend plugins for your theme, which will show a message at the top of admin pages, containing links to install the plugins.

This class uses the [TGMPA package](http://tgmpluginactivation.com), see the [documentation](http://tgmpluginactivation.com/configuration/) for more information.

```php
// Used in the examples below
$plugins = new \Nerbiz\Wordclass\Plugins();
```

You can change TGMPA configuration values with the `setConfig()` method:

```php
$plugins->setConfig([
    'capability' => 'edit_posts',
]);
```

Below is the simplest way to require or recommend plugins, just list the names of the plugins you wish to include. This assumes that the slugs matches the names (for instance, 'Disable Blog' has the slug 'disable-blog').

```php
$plugins->include([
    'Disable Blog',
    'Disable Feeds',
    'Regenerate Thumbnails',
]);
```

If a slug doesn't match the name, as is the case with the 'Yoast SEO' plugin, for example, an options array is required, containing the slug. By doing so, the other array entries also need to have an options array, which can be empty. It is also possible to make plugins required, instead of recommended, by setting the 'required' option to `true`.

```php
$plugins->include([
    'Disable Blog' => [],
    'Disable Feeds' => [],
    'Regenerate Thumbnails' => [
        'required' => true,
    ],
    'Yoast SEO' => [
        'slug' => 'wordpress-seo',
    ],
]);
```