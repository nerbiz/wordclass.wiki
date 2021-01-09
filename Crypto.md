Use this class to encrypt and decrypt values, using the 'AES-256-CBC' cipher.

The default encryption key is the SECURE_AUTH_KEY constant from wp-config.php, but **it's strongly recommended to use a different encryption key**.

```cli
// Example for generating an encryption key, using the command line
php -r "echo base64_encode(openssl_random_pseudo_bytes(32)) . PHP_EOL;"
```

```php
// Obviously, don't copy-paste this key into your own code
$crypto = new \Nerbiz\Wordclass\Crypto(
    '62Yvf/E0WB6RU1C2P5XZptpyIdTDleb69FIAO4TB9R4='
);

// CzCfwzSn1I8AuTVuVvas7Q==:PYkZh7DKy2RpV2Cxf0pkwA==
$encrypted = $crypto->encrypt('original-value');

// 'original-value'
$decrypted = $crypto->decrypt($encrypted);
```