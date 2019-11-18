These classes are used by [SettingsPageSection](https://github.com/nerbiz/wordclass/wiki/SettingsPageSection).

## Basic structure

All input field classes extend `AbstractInputField`. The constructor takes the field name, title (label) and optionally a description, though some input fields have a different constructor, as shown in the examples below. A description will be placed under the input field.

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
new \Nerbiz\Wordclass\PostInputField('post_name', 'Post label', ['page', 'post']);
new \Nerbiz\Wordclass\TextareaInputField('textarea_name', 'Textarea label');
new \Nerbiz\Wordclass\TextInputField('text_name', 'Text label');
```