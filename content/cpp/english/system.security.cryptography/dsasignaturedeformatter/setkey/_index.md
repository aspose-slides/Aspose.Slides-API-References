---
title: SetKey()
second_title: Aspose.Slides for C++ API Reference
description: Sets key to use for verification.
type: docs
weight: 27
url: /system.security.cryptography/dsasignaturedeformatter/setkey/
---
## DSASignatureDeformatter::SetKey(SharedPtr\<AsymmetricAlgorithm\>) method


Sets key to use for verification.

```cpp
void System::Security::Cryptography::DSASignatureDeformatter::SetKey(SharedPtr<AsymmetricAlgorithm> key) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| key | [SharedPtr](../../../system/sharedptr/)\<[AsymmetricAlgorithm](../../asymmetricalgorithm/)\> | [DSA](../../dsa/) algorithm that holds the public key. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **key** is null. |
| InvalidCastException | If **key** is not a [DSA](../../dsa/) algorithm. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [AsymmetricAlgorithm](../../asymmetricalgorithm/)
* Class [DSASignatureDeformatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)