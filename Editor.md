# Editor

This class is for adjusting the TinyMCE editor.

```php
// Used in the examples below
$editor = new \Nerbiz\Wordclass\Editor();
```

## Force the advanced toolbar(s) to show

```php
// This shows the advanced toolbar(s)
$editor->forceAdvanced();

// Same as above, but now the toggle button is not removed
$editor->forceAdvanced(true);
```

## Adding, removing, replacing or moving buttons

With the below methods, a button can be added after another, if the name of it is provided, but if you would like to add it as the first button of the toolbar, type 'first' instead of the other button name.

### Adding

```php
// If only the name of the button is provided,
// the button will be added at the end of the first toolbar
$editor->addButton('bold');

// The button can be added after another, if the name of it is provided
$editor->addButton('bold', 'italic');

// The button can also be added to other toolbars (2, 3 or 4),
// optionally after another
$editor->addButton('bold', null, 2);
$editor->addButton('bold', 'indent', 2);
```

### Removing

```php
// Remove a button from the first toolbar
$editor->removeButton('bold');

// Remove a button from the another toolbar (2, 3 or 4)
$editor->removeButton('indent', 2);
```

### Replacing

```php
// Replace a button in the first toolbar
$editor->replaceButton('bold', 'indent');

// Replace a button in another toolbar (2, 3 or 4)
$editor->replaceButton('indent', 'italic', 2);
```

### Moving

```php
// Move a button within the same toolbar, optionally after another
$editor->moveButton('bold', null);
$editor->moveButton('bold', 'italic');

// Move a button across toolbars, in this case from toolbar 1 to 3
$editor->moveButton('bold', null, 1, 3);
```

## Adding a plugin

Some functionality of TinyMCE is only available with plugins, like the 'table' button. You can add it with the `addPlugin()` method. If you would like to add the button as the first button of the toolbar, type 'first' instead of the other button name.

```php
// Add the 'table' button to the first toolbar, at the end
$editor->addPlugin('table');

// The button can be added after another button
$editor->addPlugin('table', 'italic');

// The button can be added after another button on another toolbar (2, 3 or 4)
$editor->addPlugin('table', 'indent', 2);
```

## Adding a shortcodes dropdown

How Shortcode objects are created is explained on [the Shortcode wiki page](https://github.com/nerbiz/wordclass/wiki/Shortcode).  
You can add shortcodes to a dropdown menu in a TinyMCE toolbar with `addShortcodesDropdown()`, so you can interactively add it to your post content using a modal dialog.

```php
use Nerbiz\Wordclass\Shortcode;

$shortcodeOne = (new Shortcode())->setTag(...) // And so on
$shortcodeTwo = (new Shortcode())->setTag(...) // And so on

// Add the shortcodes dropdown menu to the editor
$editor->addShortcodesDropdown([
    $shortcodeOne,
    $shortcodeTwo,
]);

// Like adjusting the buttons, this method also supports optionally placing
// the dropdown after another button, in another toolbar (2, 3 or 4)
$editor->addShortcodesDropdown([...], 'italic');
$editor->addShortcodesDropdown([...], 'indent', 2);
```