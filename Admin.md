## Redirecting after a login

```php
use Nerbiz\Wordclass\Admin();

$admin = new Admin();

// To an explicit URL
$admin->roleRedirect('author', 'https://example.com/logged-in/author');

// To a URL relative to the home URL
$admin->roleRedirect('editor', 'logged-in/editor');

// A wildcard to redirect any user to
$admin->roleRedirect('*', 'logged-in/any-role');
```

## Changing the footer text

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

```php
use Nerbiz\Wordclass\Admin();

$admin = new Admin();

// Add a button that moves the bar to the bottom/top of the screen
// The position is remembered using localStorage
$admin->addMoveAdminBarButton();
```