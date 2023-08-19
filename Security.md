## Removing the versions from asset URLs

A version in asset URLs is a potential security problem, though it is useful for cache busting. A version can be obscured with a hash, but then each hash still corresponds to a version, so it can still be known. That's why this method needs a salt for the hash.

```sh
# Example for generating a salt, using the command line
php -r "echo base64_encode(openssl_random_pseudo_bytes(32)) . PHP_EOL;"
```

```php
use Nerbiz\WordClass\Security;

$security = new Security();

// The method requires a salt for the hashing
$security->hashVersionParameters('62Yvf/E0WB6RU1C2P5XZptpyIdTDleb69FIAO4TB9R4=');
```
