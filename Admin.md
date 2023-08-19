## Redirecting after a login

WordPress supports redirecting a user after a successful login, but the `roleRedirects()` method makes it a bit easier. You can specify explicit URLs, or URLs relative to the home URL. A wildcard (*) can be used to redirect a user of any role, but specifically named role-redirect pairs take precedence.

```php
use Nerbiz\Wordclass\Admin();

$admin = new Admin();

// To an explicit URL
$admin->roleRedirect('author', 'https://example.com/logged-in/author');

// To a URL relative to the home URL
$admin->roleRedirect('editor', 'logged-in/editor');

// A wildcard/fallback to redirect any user to
$admin->roleRedirect('*', 'logged-in/any-role');
```

## Changing the footer text

The default admin footer text is 'Thank you for creating with WordPress', but you can change it with `footerText()` (HTML is supported).

```php
use Nerbiz\Wordclass\Admin();

$admin = new Admin();

// Replace the text
$admin->footerText('<em>Custom footer text.</em>');

// Placed before the existing text
$admin->footerText('<em>Custom footer text.</em>', 'before');

// Placed after the existing text
$admin->footerText('<em>Custom footer text.</em>', 'after');
```

## Moving the admin bar

The admin bar is shown at the top of the screen by default. This can be troublesome with fixed headers, for instance. To move the admin bar to the bottom, call the `addMoveAdminBarButton()` method. The location of the admin bar is stored in localStorage, so it stays in place when navigating the website.

```php
use Nerbiz\Wordclass\Admin();

$admin = new Admin();
$admin->addMoveAdminBarButton();
```