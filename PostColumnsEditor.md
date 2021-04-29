With this class you can adjust the columns on post overview pages.

## Adding an order-by method

Columns support sorting, and with custom columns, it is likely to also make custom order-by methods. Use the static `addOrderByMethod()` to add an order-by method. The reason that this is static, is because this way, a custom order-by method can be reused across multiple post types.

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

## Creating a PostColumnsEditor object

The constructor only takes a post type ID, and doesn't add a prefix (from [Init](https://github.com/nerbiz/wordclass/wiki/Init)), because not all post types have that prefix, like the built-in post types.

```php
// Shortened for brevity
$cptCalendarItem = new \Nerbiz\Wordclass\PostType('calendar_item');

// This example will edit the columns of a Calender item post type
$postColumnsEditor = new PostColumnsEditor([$cptCalendarItem]);

// Multiple post types can be adjusted at the same time
$postColumnsEditor = new PostColumnsEditor(['post', 'page', $cptCalendarItem]);
```

## Adding a column

In order to add a column, you first need to create a [PostColumn](https://github.com/nerbiz/wordclass/wiki/PostColumn) object.

```php
$startDateColumn = new PostColumn('start_date', 'Start date');

$postColumnsEditor->addColumn($startDateColumn);
```

## Moving a column

Use the `moveColumn()` method to move a column to the right of another column. The 'cb' column is the checkboxes column, so in this example, the 'date' column is the first column next to the checkboxes.
```php
$postColumnsEditor->moveColumn('date', 'cb');
```

## Removing a column

You can remove a column with the `removeColumn()` method.

```php
$postColumnsEditor->removeColumn('title');
```

## Setting the default ordering

To change the default ordering of the columns, which is 'date' (descending) for blog posts, for instance, use the methods shown below. The default ordering is applied when opening the page, so when no ordering has been chosen, i.e. by clicking on a column title.

```php
$postColumnsEditor->setDefaultOrderByMethod('meta_start_timestamp')
    ->setDefaultOrder('desc');
```

## Apply all settings

When all values are set, call the `apply()` method to apply them.

```php
$postColumnsEditor->apply();
```
