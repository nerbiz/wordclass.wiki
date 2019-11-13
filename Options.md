Provides access to options (i.e. settings), using the prefix set with [Init](https://github.com/nerbiz/wordclass/wiki/Options), so there is no need to re-type or remember the prefix.

The `get()` method returns `null`, if the option doesn't exist or is empty.

The `nw_get_option()` helper function is a wrapper for the `get()` method, see [Helper functions](https://github.com/nerbiz/wordclass/wiki/Init#helper-functions) for more information.

```php
// The examples below assume that the prefix 'pre' has been set with Init

$options = new \Nerbiz\Wordclass\Options();

// Get the 'pre_company_street' option value
$options->get('company_street');

// Store a value in the 'pre_company_street' option
$options->set('company_street', 'Streetname 25');

// Delete the 'pre_company_street' option
$options->delete('company_street');
```