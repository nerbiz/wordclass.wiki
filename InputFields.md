These classes are used by [SettingsPageSection](https://github.com/nerbiz/wordclass/wiki/SettingsPageSection).

## Basic structure

All input field classes extend `AbstractInputField`. The constructor takes the field name, label and optionally a description, though some input fields have a different constructor, as shown in the examples below. If a description is set, it will be placed under the input field.

These are all the available input fields:

```php
// The namespace of these input fields is \Nerbiz\Wordclass\InputFields

// Not an input field, but a useful way to add a title and/or description for the fields below it
new DescriptionText('Title', 'Description for the fields below');

// Example with a description
new CheckboxField('checkbox_name', 'Checkbox label', 'Checkbox description');

// TinyMCE editor
new EditorInputField('editor_name', 'Editor label');

new MediaInputField('media_name', 'Media label');

new PasswordInputField('password_name', 'Password label');

// A post selector, the extra parameter takes an array of post types
// The saved option will contain the ID of the chosen post
new PostInputField('post_name', 'Post label', null, ['page', 'post']);

// The radio buttons input field takes an extra parameter,
// containing the radio buttons in value:label pairs
new RadioButtonsInputField('choice_name', 'Choice label', null, [
    'option-1' => 'Option 1',
    'option-2' => 'Option 2',
]);

new TextareaInputField('textarea_name', 'Textarea label');

new TextInputField('text_name', 'Text label');
```

## The name of an input field

The format for an input field's name is 'prefix_sectionId_fieldName'. So if the prefix is 'pfx', and the `SettingsPageSection` ID is 'contact', and the field name is 'phone_number', the full name will be 'pfx_contact_phone_number', which is then also the name of the option.

When using the [Options](https://github.com/nerbiz/wordclass/wiki/Options) class, the prefix is added automatically, so `$options->get('contact_phone_number')` or `nw_get_option('contact_phone_number')` will then suffice.
