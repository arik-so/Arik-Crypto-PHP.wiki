Welcome to the Arik-Crypto-PHP wiki!

# Installation

To install, go to your PHP project directory and run the following commands:

```
composer require arik/arik-crypto
composer install
```

# Usage

## AES
AES is an algorithm for symmetric encryption. This library uses AES-256 in CBC mode. In order to use it in your file, you should include the namespace.

```php
use ArikCrypto\AES;
```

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

### Key Derivation
Occasionally, you need to use some textual input, like a password, to use as a key. However, as the input can be of arbitrary length, in order to bring it to 256 bits, we apply a sha256 hash and encode it in base64.

```php
$arbitraryText = 'correcthorsebatterystaple';
$derivedKey = AES::deriveKey($arbitraryText); // y+a+smR5tWjl8VtQIXxsg8DuBR3E5SK5hA2OKR1qr0Y=
```

## RSA
## ECC
Elliptic curve cryptography is asymmetric, and it allows both encryption and signing operations. This particular library only has the ECDSA part (Elliptic Curve Digital Signing Algorithm), in a manner that is compatible with Bitcoin to facilitate standardized formats.