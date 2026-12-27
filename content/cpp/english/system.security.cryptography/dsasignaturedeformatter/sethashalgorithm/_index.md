---
title: SetHashAlgorithm()
second_title: Aspose.Slides for C++ API Reference
description: Sets hash algorithm to use.
type: docs
weight: 14
url: /system.security.cryptography/dsasignaturedeformatter/sethashalgorithm/
---
## DSASignatureDeformatter::SetHashAlgorithm(String) method


Sets hash algorithm to use.

```cpp
void System::Security::Cryptography::DSASignatureDeformatter::SetHashAlgorithm(String strName) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| strName | [String](../../../system/string/) | Hash algorithm name. Should be "SHA1", "SHA256", "SHA384" or "SHA512". |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **strName** is null. |
| CryptographicUnexpectedOperationException | If the hash algorithm is not supported. |


## See Also

* Class [String](../../../system/string/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)