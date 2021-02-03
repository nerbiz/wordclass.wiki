This class is used for [PostColumnsEditor](https://github.com/nerbiz/wordclass/wiki/PostColumnsEditor).

## Creating a PostColumn object

The constructor of `PostColumn` takes the ID and title of a column. The ID is the name/identifier of the column, and the title shows at the top of the column.

```php
$startDateColumn = (new PostColumn('start_date', 'Start date'));
```

## Making the column sortable

Created columns are not sortable by default, but you can make them with the `setOrderBy()` method. The order-by method used in this example is defined on the [PostColumnsEditor](https://github.com/nerbiz/wordclass/wiki/PostColumnsEditor) wiki page.

```php
$startDateColumn->setOrderBy('meta_start_timestamp');
```

## Placing the column

If you don't specify this, the column will be placed at the end. To make it the first column, set the value to 'cb', because that is the column with checkboxes, where it's going to be placed after.

```php
// Place it after the 'Title' column
$startDateColumn->setAfter('title');

// Make it the first column
$startDateColumn->setAfter('cb');
```

## Defining the contents of the column cells

Rendering each column cell is done with a callback, which you can set with `setRenderFunction()`, this callback will get the post ID of the current row.

```php
$startDateColumn->setRenderFunction(function (int $postId) {
    // This example formats a date, based on a meta value
    $startTimestamp = get_post_meta($postId, '_start_timestamp', true);

    if (trim($startTimestamp) !== '') {
        return date('j F Y, G:i', $startTimestamp);
    }

    return '-';
});
```