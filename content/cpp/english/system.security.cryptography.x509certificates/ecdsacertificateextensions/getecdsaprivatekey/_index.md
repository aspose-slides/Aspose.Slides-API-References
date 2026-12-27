---
title: GetECDsaPrivateKey()
second_title: Aspose.Slides for C++ API Reference
description: Gets ECDsa private key from the certificate.
type: docs
weight: 14
url: /system.security.cryptography.x509certificates/ecdsacertificateextensions/getecdsaprivatekey/
---
## ECDsaCertificateExtensions::GetECDsaPrivateKey(const SharedPtr\<X509Certificate2\>&) method


Gets [ECDsa](../../../system.security.cryptography/ecdsa/) private key from the certificate.

```cpp
static SharedPtr<ECDsa> System::Security::Cryptography::X509Certificates::ECDsaCertificateExtensions::GetECDsaPrivateKey(const SharedPtr<X509Certificate2> &certificate)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| certificate | const [SharedPtr](../../../system/sharedptr/)\<[X509Certificate2](../../x509certificate2/)\>& | The certificate. |

### Return Value

[ECDsa](../../../system.security.cryptography/ecdsa/) private key or nullptr if the certificate doesn't have [ECDsa](../../../system.security.cryptography/ecdsa/) private key.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ECDsa](../../../system.security.cryptography/ecdsa/)
* Class [X509Certificate2](../../x509certificate2/)
* Class [ECDsaCertificateExtensions](../)
* Namespace [System::Security::Cryptography::X509Certificates](../../)
* Library [Aspose.Slides](../../../)