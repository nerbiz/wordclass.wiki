This class is used for [PostColumnsEditor](https://github.com/nerbiz/wordclass/wiki/PostColumnsEditor).

## Creating a `PostColumn` object

The constructor of `PostColumn` takes the ID and title of a column. The ID is for internal use, and the titel shows at the top of the column.

```php
$startDateColumn = (new PostColumn('start_date', 'Start date'))
```

```php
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