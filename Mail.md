This class is used to send e-mail from your website using SMTP.

This will add the Settings > SMTP Settings page, which contains a tab for setting the SMTP credentials, as well as a tab to test if the SMTP server works.

The default encryption key is the SECURE_AUTH_KEY constant from wp-config.php, but **it's strongly recommended to use a different encryption key**. Internally, this class uses the [Crypto class](https://github.com/nerbiz/wordclass/wiki/Crypto).

```cli
// Example for generating an encryption key, using the command line
php -r "echo base64_encode(openssl_random_pseudo_bytes(32)) . PHP_EOL;"
```

```php
// An encryption key is used for storing the SMTP password securely
// Obviously, don't copy-paste this key into your own code
$mail = new \Nerbiz\Wordclass\Mail(
    '62Yvf/E0WB6RU1C2P5XZptpyIdTDleb69FIAO4TB9R4='
);
$mail->addSmtpSupport();
```