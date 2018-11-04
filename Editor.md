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

### Adding

```php
// If only the name of the button is provided,
// it will be added at the end of the first toolbar
Factory::make('Editor')->addButton('bold');

// A button can be added after another, if the name of it is provided
Factory::make('Editor')->addButton('bold', 'italic');

// It can also be added to other toolbars (2, 3 or 4), optionally after another
Factory::make('Editor')->addButton('bold', null, 2);
Factory::make('Editor')->addButton('bold', 'indent', 2);
```

### Removing

```php
Factory::make('Editor')->removeButton('bold');
Factory::make('Editor')->removeButton('indent', 2);
Factory::make('Editor')->removeButton('indent', 2, 'italic');
```

### Replacing

This method is added for semantics, and is similar to removing a button and providing a replacement. Only the order of parameters differs.

```php
Factory::make('Editor')->replaceButton('indent', 'italic', 2);
```

### Moving

```php
Factory::make('Editor')->moveButton('bold', 'italic');
Factory::make('Editor')->moveButton('bold', null, 1, 3);
```