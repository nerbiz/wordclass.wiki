With this class you can adjust the columns on post overview pages.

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

In order to add a column, you first need to create a `PostColumn` instance:

```php
// The constructor needs a name (identifier) and column title
$startDateColumn = (new PostColumn('start_date', 'Start date'))
    // The order-by method to use when sorting this column
    // (The default is 'date')
    ->setOrderBy('meta_start_timestamp')
    // The column to place this column after
    ->setAfter('title')
    // The callback function that decides what to put in cells in this column
    // This callback will only receive the ID of the post of a row
    ->setRenderFunction(function (int $postId) {
        $startTimestamp = get_post_meta($postId, '_start_timestamp', true);
        if (trim($startTimestamp) !== '') {
            return date('j F Y, G:i');
        }
        return '-';
    });
```

Adjust columns with the `PostColumnsEditor` class:

```php
// The constructor needs a post type ID
// Note that a prefix needs to be provided, it will not be automatically prepended
(new PostColumnsEditor('pre_calendar_item'))
    ->addColumn($startDateColumn)
    // Remove a column if needed
    ->removeColumn('title')
    // The default order-by method (and order) when opening the post overview page
    ->setDefaultOrderByMethod('meta_start_timestamp')
    ->setDefaultOrder('desc')
    // Don't forget this one, or nothing will happen
    ->apply();
```