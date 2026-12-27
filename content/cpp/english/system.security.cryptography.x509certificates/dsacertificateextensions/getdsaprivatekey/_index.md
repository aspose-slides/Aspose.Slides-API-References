---
title: GetDSAPrivateKey()
second_title: Aspose.Slides for C++ API Reference
description: Gets DSA private key from the certificate.
type: docs
weight: 14
url: /system.security.cryptography.x509certificates/dsacertificateextensions/getdsaprivatekey/
---
## DSACertificateExtensions::GetDSAPrivateKey(const SharedPtr\<X509Certificate2\>&) method


Gets [DSA](../../../system.security.cryptography/dsa/) private key from the certificate.

```cpp
static SharedPtr<DSA> System::Security::Cryptography::X509Certificates::DSACertificateExtensions::GetDSAPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| certificate | const [SharedPtr](../../../system/sharedptr/)\<[X509Certificate2](../../x509certificate2/)\>& | The certificate. |

### Return Value

[DSA](../../../system.security.cryptography/dsa/) private key or nullptr if the certificate doesn't have [DSA](../../../system.security.cryptography/dsa/) private key.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSA](../../../system.security.cryptography/dsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [DSACertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Slides](../../../)