These classes are used by [SettingsPageSection](https://github.com/nerbiz/wordclass/wiki/SettingsPageSection).

## Basic structure

All input field classes extend `AbstractInputField`. The constructor takes the field name, title (label) and optionally a description, though some input fields have a different constructor, as shown in the examples below. If a description is set, it will be placed under the input field.

These are all the available input fields:

```php
// Example with a description
new \Nerbiz\Wordclass\CheckboxField('checkbox_name', 'Checkbox label', 'Checkbox description');

// TinyMCE editor
new \Nerbiz\Wordclass\EditorInputField('editor_name', 'Editor label');

new \Nerbiz\Wordclass\MediaInputField('media_name', 'Media label');

new \Nerbiz\Wordclass\PasswordInputField('password_name', 'Password label');

// A post selector, the extra parameter takes an array of post types
// The saved option will contain the ID of the chosen post
new \Nerbiz\Wordclass\PostInputField('post_name', 'Post label', null, ['page', 'post']);

new \Nerbiz\Wordclass\TextareaInputField('textarea_name', 'Textarea label');

new \Nerbiz\Wordclass\TextInputField('text_name', 'Text label');
```

## The name of an input field

The format for an input field's name is 'prefix_sectionId_fieldName'. So if the prefix is 'pfx', the `SettingsPageSection` ID is 'contact', and the field name is 'phone_number', the full name will be 'pfx_contact_phone_number', which is then also the name of the option.

When using the [Options](https://github.com/nerbiz/wordclass/wiki/Options) class, the prefix is added automatically, so `$options->get('contact_phone_number')` or `nw_get_option('contact_phone_number')` will then suffice.