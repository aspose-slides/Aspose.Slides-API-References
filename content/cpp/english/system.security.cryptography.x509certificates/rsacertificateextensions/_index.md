---
title: RSACertificateExtensions
second_title: Aspose.Slides for C++ API Reference
description: Provides methods to retrieve RSA keys from X509Certificate2 objects.
type: docs
weight: 40
url: /system.security.cryptography.x509certificates/rsacertificateextensions/
---
## RSACertificateExtensions class


Provides methods to retrieve [RSA](../../system.security.cryptography/rsa/) keys from [X509Certificate2](../x509certificate2/) objects.

```cpp
class RSACertificateExtensions
```

## Methods

| Method | Description |
| --- | --- |
| static [SharedPtr](../../system/sharedptr/)\<[RSA](../../system.security.cryptography/rsa/)\> [GetRSAPrivateKey](./getrsaprivatekey/)(const [SharedPtr](../../system/sharedptr/)\<[X509Certificate2](../x509certificate2/)\>&) | Gets [RSA](../../system.security.cryptography/rsa/) private key from the certificate. |
| static [SharedPtr](../../system/sharedptr/)\<[RSA](../../system.security.cryptography/rsa/)\> [GetRSAPublicKey](./getrsapublickey/)(const [SharedPtr](../../system/sharedptr/)\<[X509Certificate2](../x509certificate2/)\>&) | Gets [RSA](../../system.security.cryptography/rsa/) public key from the certificate. |
## See Also

* Namespace [System::Security::Cryptography::X509Certificates](../)
* Library [Aspose.Slides](../../)