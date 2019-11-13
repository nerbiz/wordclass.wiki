This class is used to send e-mail from your website using SMTP.

This will add the Settings > SMTP Settings page, which contains a tab for setting the SMTP credentials, as well as a tab to test if the SMTP server works.

```php
// Generate an encryption key
$encryptionKey = base64_encode(openssl_random_pseudo_bytes(32));

// An encryption key is needed for storing the SMTP password securely
$mail = new \Nerbiz\Wordclass\Mail($encryptionKey);
$mail->addSmtpSupport();
```