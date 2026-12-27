---
title: SetHashAlgorithm()
second_title: Aspose.Slides for C++ API Reference
description: Sets hash algorithm to use.
type: docs
weight: 27
url: /system.security.cryptography/dsasignatureformatter/sethashalgorithm/
---
## DSASignatureFormatter::SetHashAlgorithm(String) method


Sets hash algorithm to use.

```cpp
void System::Security::Cryptography::DSASignatureFormatter::SetHashAlgorithm(String strName) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| strName | [String](../../../system/string/) | Hash algorithm name. Should be "SHA1", "SHA256", "SHA384" or "SHA512". |

### Exceptions

| Exception | Description |
| --- | --- |
| CryptographicUnexpectedOperationException | If the hash algorithm is not supported. |


## See Also

* Class [String](../../../system/string/)
* Class [DSASignatureFormatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)