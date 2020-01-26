This class is used to edit page-related things.

## Creating a Pages object

The Theme class doesn't have a constructor.

```php
$pages = new \Nerbiz\Wordclass\Pages();
```

## Setting an automatic window title

Wordpress has a feature of making its own `<title>` tags, and the method `automaticWindowTitle()` enables that. Please note that when using this, you can't have your own `<title>` tag in `<head>`, and can't use the `wp_title()` function.

```php
$pages->automaticWindowTitle();
```

## Changing the separator in the window title

The default window title format is 'About us &#8211; Company name', but you can change that dash to something else.

```php
$pages->setWindowTitleSeparator('&middot;');
```

## Setting the 404 and search page titles

Changing the page titles of the 404 and search pages usually requires some research, or a plugin, or both. With the methods below, you can easily change those titles. You might want to use the `get_search_query()` Wordpress function, to show the searchterm(s) in the title.

```php
$pages->set404PageTitle('Not found')
    ->setSearchPageTitle(sprintf(__('You searched for '%s'), get_search_query()));
```

## Disable the search functionality

If for some reason searching isn't needed on your website, you can disable it with the `disableSearchFunctionality()` method:

```php
$pages->disableSearchFunctionality();
```
