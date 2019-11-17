Use this class to easily create post types.

Every method is explained below, and a full example is shown at the bottom.

## Creating a PostType object

The `PostType` constructor takes only the ID of the post type, which is used in `get_posts()` and other places. This ID is automatically prefixed with the prefix set in [Init](https://github.com/nerbiz/wordclass/wiki/Init).

```php
// This example assumes that 'pfx' is the prefix

// The post type will be registered as 'pfx_calendar_item'
$postType = new PostType('calendar_item');
```
