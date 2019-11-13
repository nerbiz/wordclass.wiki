Use this class to encrypt and decrypt values, using the 'AES-256-CBC' cipher.

This is also used in [the Mail class](https://github.com/nerbiz/wordclass/wiki/Mail), to store an SMTP password securely.

```php
// Example for generating an encryption key, store this somewhere
$encryptionKey = base64_encode(openssl_random_pseudo_bytes(32));
```

```php
$crypto = new \Nerbiz\Wordclass\Crypto($encryptionKey);

// CzCfwzSn1I8AuTVuVvas7Q==:PYkZh7DKy2RpV2Cxf0pkwA==
$encrypted = $crypto->encrypt('original-value');

// 'original-value'
$decrypted = $crypto->decrypt($encrypted);
```