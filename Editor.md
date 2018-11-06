# Editor
```Nerbiz\Wordclass\Editor```

This class is for adjusting the TinyMCE editor;

## Force the advanced toolbar(s) to show

```php
// This shows the advanced toolbar(s)
Factory::make('Editor')->forceAdvanced();

// Same as above, but now the toggle button is not removed
Factory::make('Editor')->forceAdvanced(true);
```

## Adding, removing, replacing or moving buttons

With the below methods, a button can be added after another, if the name of it is provided, but if you would like to add it as the first button of the toolbar, type 'first' instead of the other button name.

### Adding

```php
// If only the name of the button is provided,
// the button will be added at the end of the first toolbar
Factory::make('Editor')->addButton('bold');

// The button can be added after another, if the name of it is provided
Factory::make('Editor')->addButton('bold', 'italic');

// The button can also be added to other toolbars (2, 3 or 4),
// optionally after another
Factory::make('Editor')->addButton('bold', null, 2);
Factory::make('Editor')->addButton('bold', 'indent', 2);
```

### Removing

```php
// Remove a button from the first toolbar
Factory::make('Editor')->removeButton('bold');

// Remove a button from the another toolbar (2, 3 or 4)
Factory::make('Editor')->removeButton('indent', 2);
```

### Replacing

```php
// Replace a button in the first toolbar
Factory::make('Editor')->replaceButton('bold', 'indent');

// Replace a button in another toolbar (2, 3 or 4)
Factory::make('Editor')->replaceButton('indent', 'italic', 2);
```

### Moving

```php
// Move a button within the same toolbar, optionally after another
Factory::make('Editor')->moveButton('bold', null);
Factory::make('Editor')->moveButton('bold', 'italic');

// Move a button across toolbars, in this case from toolbar 1 to 3
Factory::make('Editor')->moveButton('bold', null, 1, 3);
```

## Adding a plugin

Some functionality of TinyMCE is only available with plugins, like the 'table' button. You can add it with the `addPlugin()` method. If you would like to add the button as the first button of the toolbar, type 'first' instead of the other button name.

```php
// Add the 'table' button to the first toolbar, at the end
Factory::make('Editor')->addPlugin('table');

// The button can be added after another button
Factory::make('Editor')->addPlugin('table', 'italic');

// The button can be added after another button on another toolbar (2, 3 or 4)
Factory::make('Editor')->addPlugin('table', 'indent', 2);
```

## Adding a shortcodes dropdown

How Shortcode objects are created is explained on [the Shortcode wiki page](https://github.com/nerbiz/wordclass/wiki/Shortcode).  
You can add shortcodes to a dropdown menu in a TinyMCE toolbar with `addShortcodesDropdown()`, so you can interactively add it to your post content using a modal dialog.

```php
$shortcodeOne = Factory::make('Shortcode')->setTag(... // And so on
$shortcodeTwo = Factory::make('Shortcode')->setTag(... // And so on

// Add the shortcodes dropdown menu to the editor
Factory::make('Editor')->addShortcodesDropdown([
    $shortcodeOne,
    $shortcodeTwo,
]);

// Like adjusting the buttons, this method also supports optionally placing the dropdown
// after another button, in another toolbar (2, 3 or 4)
Factory::make('Editor')->addShortcodesDropdown([...], 'italic');
Factory::make('Editor')->addShortcodesDropdown([...], 'indent', 2);
```