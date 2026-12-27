---
title: GetDSAPublicKey()
second_title: Aspose.Slides for C++ API Reference
description: Gets DSA public key from the certificate.
type: docs
weight: 1
url: /system.security.cryptography.x509certificates/dsacertificateextensions/getdsapublickey/
---
## DSACertificateExtensions::GetDSAPublicKey(const SharedPtr\<X509Certificate2\>&) method


Gets [DSA](../../../system.security.cryptography/dsa/) public key from the certificate.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| certificate | const [SharedPtr](../../../system/sharedptr/)\<[X509Certificate2](../../x509certificate2/)\>& | The certificate. |

### Return Value

[DSA](../../../system.security.cryptography/dsa/) public key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) public key.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Slides](../../../)