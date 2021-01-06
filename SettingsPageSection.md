This class is used by [SettingsPage](https://github.com/nerbiz/wordclass/wiki/SettingsPage).

## Creating a SettingsPageSection object

The constructor takes the section ID, title, subtitle and an array of [InputFields](https://github.com/nerbiz/wordclass/wiki/InputFields). The global prefix (from [Init](https://github.com/nerbiz/wordclass/wiki/Init)) and the section ID are prepended to the input fields' names, to help making them unique.

There are many types of input fields, refer to [InputFields](https://github.com/nerbiz/wordclass/wiki/InputFields) for more information. The field name format is also explained there.

```php
use Nerbiz\Wordclass\SettingsPageSection;
use Nerbiz\Wordclass\InputFields\TextInputField;

$section = new SettingsPageSection('social', 'Social media', null, [
    // The option name will be 'pfx_social_facebook_url', assuming the prefix is 'pfx'
    new TextInputField('facebook_url', 'Facebook URL'),
    new TextInputField('twitter_url', 'Twitter URL'),
    new TextInputField('instagram_url', 'Instagram URL'),
]);
```