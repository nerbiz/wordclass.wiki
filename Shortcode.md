To make a shortcode, this class is actually more cumbersome than the normal Wordpress `add_shortcode()` function.

The added value of this class, so what it does make easier, is that it can be used in with [Editor](https://github.com/nerbiz/wordclass/wiki/Editor#adding-a-shortcodes-dropdown), so that shortcodes are accessible from a dropdown in the TinyMCE editor.

**Basically, there is no point to using this class, unless you want to add a shortcodes dropdown in the TinyMCE editor.**

## Using premade shortcodes

Wordclass contains some premade shortcodes, which you can add with the `Premade\Shortcodes` class:

```php
$premadeShortcodes = new Nerbiz\Wordclass\Premade\Shortcodes();

// Outputs 'https://example.com/'
$premadeShortcodes->homeUrl();
// Outputs 'https://example.com/employees/employee-name'
$premadeShortcodes->homeUrl('employees/employee-name');

// Outputs a link to a page
$premadeShortcodes->pageLink();
```

## Creating a new Shortcode object

The constructor takes the tag of the shortcode, and a boolean indicating whether the shortcode is enclosing (defaults to false).

Enclosing: `[tag attribute="value"]...[/tag]`  
Not enclosing: `[tag attribute="value"]`

```php
$shortcode = new Shortcode('home_url', false);
```

## Adding attributes

```php
$shortcode->addAttribute('...');
```