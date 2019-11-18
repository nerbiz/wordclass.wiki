With this class you can adjust the columns on post overview pages.

## Adding an order-by method

Columns support sorting, and with custom columns, it is likely to also make custom order-by methods. Use the static `addOrderByMethod()` to add an order-by method. The reason that this is static, is because this way, multiple custom columns can use the same custom order-by method.

```php
// Add an order-by method, by providing a name and a callback
// The callback will only receive a `WP_Query` object
PostColumnsEditor::addOrderByMethod(
    'meta_start_timestamp',
    function (WP_Query $query) {
        // Set the query properties for this order-by method
        $query->set('orderby', 'meta_value_num');
        $query->set('meta_key', '_start_timestamp');
    }
);
```

## Adjust columns

In order to add a column, you first need to create a [PostColumn](https://github.com/nerbiz/wordclass/wiki/PostColumn) instance.

Adjust columns with the `PostColumnsEditor` class:

```php
// The constructor needs a post type ID
// Note that a prefix needs to be provided, it will not be automatically prepended
(new PostColumnsEditor('pfx_calendar_item'))
    ->addColumn($startDateColumn)
    // Remove a column if needed
    ->removeColumn('title')
    // The default order-by method (and order) when opening the post overview page
    ->setDefaultOrderByMethod('meta_start_timestamp')
    ->setDefaultOrder('desc')
    // Don't forget this one, or nothing will happen
    ->apply();
```