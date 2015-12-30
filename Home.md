Welcome to the Arik-Crypto-PHP wiki!

# Installation

To install, go to your PHP project directory and run the following commands:

```
composer require arik/arik-crypto
composer install
```

# Usage

## AES
AES is an algorithm for symmetric encryption. This library uses AES-256 in CBC mode.

### Key Generation
AES-256 requires the keys to be 256 bits (32 bytes). CBC mode also requires an initialization vector which should be 128 bits (16 bytes). This library returns and takes both encoded in base64.

```php
$key = AES::generateKey(); // 512g6Wu+1N3GK+J+/EvjzS3FEYvooozCMPvjTCFMnT4=
$iv = AES::generateInitializationVector(); // xKdiIUKTNPhFRcxGJu7dIg== 
```

### Encryption
```php 
$message = 'Hello World!';
$encryptedBlob = AES::encryptAndBase64($message, $key, $iv); // 3UrPdia76Lk9KC+5CuFHiA==
```

### Decryption
```php 
$decrypted = AES::decryptBase64($encryptedBlob, $key, $iv); // Hello World!
```

## RSA
## ECC