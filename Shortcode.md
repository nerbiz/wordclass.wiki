To make a shortcode, this class is actually more cumbersome than the normal Wordpress `add_shortcode()` function.

The added value of this class, so what it does make easier, is that it can be used in with [Editor](https://github.com/nerbiz/wordclass/wiki/Editor#adding-a-shortcodes-dropdown), so that shortcodes are accessible from a dropdown in the TinyMCE editor.

## Creating a new Shortcode object

The constructor takes the tag of the shortcode, and a boolean indicating whether the shortcode is enclosing (defaults to false).

Enclosing: [code attribute="value"]...[/code]
Not enclosing: [code attribute="value"]

```php
$shortcode = new Shortcode('home_url', false);
```
