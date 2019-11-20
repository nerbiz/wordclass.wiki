## Adding a breadcrumb

The reason why this is in the Yoast class, is that it uses the `wpseo_breadcrumb_links` filter of the [Yoast SEO plugin](https://wordpress.org/plugins/wordpress-seo/).

In some cases, a parent page link is not shown in the breadcrumbs, or you want to add a link regardless. You can do that with the `addBreadcrumb()` method, which takes a post type ID or [PostType](https://github.com/nerbiz/wordclass/wiki/PostType) object, a post ID to link to and optionally an offset (defaults to -1, meaning it's the second last breadcrumb).

```php
$yoast = new Yoast();

// Shortened for brevity
$postType = new PostType('calendar_item');

// Add a breadcrumb linking to post ID 23 at the default offset
// On a calendar item page
$yoast->addBreadcrumb($postType, 23);
// Does the same as this, assuming the prefix 'pfx' is set in Init
$yoast->addBreadcrumb('pfx_calendar_item', 23);

// Add a breadcrumb as the third last item
$yoast->addBreadcrumb($postType, 23, -2);
```