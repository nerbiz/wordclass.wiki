The Wordpress Settings API can be a bit confusing or overwhelming, and this class aims to make it a lot easier. In previous versions, it used the Settings API, but since v2.0 it creates its own page, for more control.

## Creating a SettingsPage object

```php
// There is no constructor
$settingsPage = new \Nerbiz\Wordclass\SettingsPage();
```

## Setting the page title

The page title defaults to 'Theme settings', but you can customize it with `setPageTitle()`. This will be used as the title on the page, but also in the admin menu.

```php
$settingsPage->setPageTitle('General settings');
```

## Setting the parent page

To make the settings page a subpage of an existing page, use the `setParentSlug()` method. This can be either the slug of the parent menu item, or a filename of a standard Wordpress admin page.

```php
// Add the page as a subpage of the normal Settings page
$settingsPage->setParentSlug('options-general.php');
```

## Setting the page slug

By default, the slug is derived from the page title, e.g. 'General settings' becomes 'general-settings'. If you wish to customize it, use the `setPageSlug()` method.

```php
$settingsPage->setPageSlug('custom-settings-page');
```

## Setting the required capability

As with the Settings API, the default required capability is 'manage_options', and you can change that to allow non-admins to also be able to work with the settings page. It is also possible to set the capability by role, for when you don't know which capability you need to set.

See the [Wordpress roles and capabilities](https://wordpress.org/support/article/roles-and-capabilities/) for the full list of available capabilities.

```php
// Setting the capability by its name
$settingsPage->setCapability('edit_posts');

// Setting the capability by user role
// All possibilities are listed here
$settingsPage->setCapabilityByRole('superadmin');
$settingsPage->setCapabilityByRole('admin');
$settingsPage->setCapabilityByRole('editor');
$settingsPage->setCapabilityByRole('author');
$settingsPage->setCapabilityByRole('contributor');
$settingsPage->setCapabilityByRole('subscriber');
```

## Setting the menu icon

The default menu icon is 'dashicons-admin-settings', but you can change that with the `setIcon()` method. This won't have an effect if the settings page is a subpage, because those don't have an icon.

Refer to the [Wordpress dashicons](https://developer.wordpress.org/resource/dashicons) to see which icons are available.

```php
$settingsPage->setIcon('dashicons-admin-generic');
```

## Setting the menu position

If this value is not set, it will be whatever Wordpress does by default. Subpages will be added as the last item under the parent menu item by default.

```php
$settingsPage->setMenuPosition(6);
```

## Adding sections to the page

Use the `addSection()` method to add settings sections to the page.

This method requires a [SettingsPageSection](https://github.com/nerbiz/wordclass/wiki/SettingsPageSection) object as its only parameter.

```php
use Nerbiz\Wordclass\SettingsPageSection;
use Nerbiz\Wordclass\InputFields\TextInputField;

$settingsPage->addSection(
    new SettingsPageSection('social', 'Social media', null, [
        new TextInputField('facebook_url', 'Facebook'),
        new TextInputField('twitter_url', 'Twitter'),
        new TextInputField('instagram_url', 'Instagram'),
    ])
);
```

## Creating the settings page

When all the values have been set, call the `create()` method to create the settings page.

```php
$settingsPage->create();
```