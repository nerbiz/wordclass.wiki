Use this class to encrypt and decrypt values, using the 'AES-256-CBC' cipher.

```sh
# Example for generating an encryption key, using the command line
php -r "echo base64_encode(openssl_random_pseudo_bytes(32)) . PHP_EOL;"
```

```php
// Obviously, don't copy-paste this key into your own code
$encrypter = new \Nerbiz\Wordclass\Encrypter(
    '62Yvf/E0WB6RU1C2P5XZptpyIdTDleb69FIAO4TB9R4='
);

$encrypted = $encrypter->encrypt('original-value');
$decrypted = $encrypter->decrypt($encrypted);
```