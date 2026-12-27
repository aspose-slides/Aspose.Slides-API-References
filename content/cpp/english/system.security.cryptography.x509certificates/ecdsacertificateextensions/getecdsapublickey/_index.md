---
title: GetECDsaPublicKey()
second_title: Aspose.Slides for C++ API Reference
description: Gets ECDsa public key from the certificate.
type: docs
weight: 1
url: /system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsapublickey/
---
## ECDsaCertificateExtensions::GetECDsaPublicKey(const SharedPtr\<X509Certificate2\>&) method


Gets [ECDsa](../../../system.security.cryptography/ecdsa/) public key from the certificate.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPublicKey(const SharedPtr<X509Certificate2> &certificate)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| certificate | const [SharedPtr](../../../system/sharedptr/)\<[X509Certificate2](../../x509certificate2/)\>& | The certificate. |

### Return Value

[ECDsa](../../../system.security.cryptography/ecdsa/) public key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) public key.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Slides](../../../)