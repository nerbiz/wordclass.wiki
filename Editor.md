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
Factory::make('Editor')->addButton('bold');
Factory::make('Editor')->addButton('bold', $after = 'italic');
Factory::make('Editor')->addButton('bold', $after = 'indent', 2);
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