---
title: GetRSAPublicKey()
second_title: Aspose.Slides for C++ API Reference
description: Gets RSA public key from the certificate.
type: docs
weight: 1
url: /system.security.cryptography.x509certificates/rsacertificateextensions/getrsapublickey/
---
## RSACertificateExtensions::GetRSAPublicKey(const SharedPtr\<X509Certificate2\>&) method


Gets [RSA](../../../system.security.cryptography/rsa/) public key from the certificate.

```cpp
static SharedPtr<RSA> System::Security::Cryptography::X509Certificates::RSACertificateExtensions::GetRSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| certificate | const [SharedPtr](../../../system/sharedptr/)\<[X509Certificate2](../../x509certificate2/)\>& | The certificate. |

### Return Value

[RSA](../../../system.security.cryptography/rsa/) public key or nullptr if the certificate doesn't have [RSA](../../../system.security.cryptography/rsa/) public key.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [RSA](../../../system.security.cryptography/rsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [RSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Slides](../../../)