# Admin
```Nerbiz\Wordclass\Admin```

## Redirecting after a login

Wordpress supports redirecting a user after a successful login, but the `roleRedirects()` method makes it a bit easier. You can specify explicit URLs, or URLs relative to the home URL. A wildcard (*) can be used to redirect a user of any role, but specifically named role-redirect pairs take precedence.

```php
Factory::make('Admin')->roleRedirects([
    // To an explicit URL
    'author' => 'https://example.com/logged-in/author',

    // To a URL relative to the home URL
    'editor' => 'logged-in/editor',

    // A wildcard/fallback to redirect any user to
    '*'      => 'logged-in/any-role',
]);
```

## Changing the footer text

The default admin footer text is 'Thank you for creating with Wordpress', but you can change it with `footerText()` (HTML is supported).

```php
// Replace the text
Factory::make('Admin')->footerText('<em>Custom footer text.</em>');

// Placed before the existing text
Factory::make('Admin')->footerText('<em>Custom footer text.</em>', 'before');

// Placed after the existing text
Factory::make('Admin')->footerText('<em>Custom footer text.</em>', 'after');
```