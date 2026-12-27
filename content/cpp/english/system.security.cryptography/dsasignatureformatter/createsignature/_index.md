---
title: CreateSignature()
second_title: Aspose.Slides for C++ API Reference
description: Creates the DSA signature for the specified hash.
type: docs
weight: 14
url: /system.security.cryptography/dsasignatureformatter/createsignature/
---
## DSASignatureFormatter::CreateSignature(ArrayPtr\<uint8_t\>) method


Creates the [DSA](../../dsa/) signature for the specified hash.

```cpp
ArrayPtr<uint8_t> System::Security::Cryptography::DSASignatureFormatter::CreateSignature(ArrayPtr<uint8_t> rgbHash) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| rgbHash | [ArrayPtr](../../../system/arrayptr/)\<**uint8_t**\> | Hash for the data to sign. |

### Return Value

Calculated signature.

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **rgbHash** is null. |
| CryptographicUnexpectedOperationException | If the key or the hash algorithm is not set. |


## See Also

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [DSASignatureFormatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)