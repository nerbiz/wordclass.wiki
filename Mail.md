This class is used to send e-mail from your website using SMTP.

This will add the Settings > SMTP Settings page, which contains a tab for setting the SMTP credentials, as well as a tab to test if the SMTP server works.

The default encryption key is the SECURE_AUTH_KEY constant from wp-config.php, but I strongly suggest generating a new encryption key. Internally, this class uses the [Crypto class](https://github.com/nerbiz/wordclass/wiki/Crypto).

```php
// Example for generating an encryption key, store this somewhere
$encryptionKey = base64_encode(openssl_random_pseudo_bytes(32));
```

```php
// An encryption key is used for storing the SMTP password securely
$mail = new \Nerbiz\Wordclass\Mail($encryptionKey);
$mail->addSmtpSupport();
```