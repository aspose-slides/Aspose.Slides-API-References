---
title: SetKey()
second_title: Aspose.Slides for C++ API Reference
description: Sets key to use for signing.
type: docs
weight: 40
url: /system.security.cryptography/dsasignatureformatter/setkey/
---
## DSASignatureFormatter::SetKey(SharedPtr\<AsymmetricAlgorithm\>) method


Sets key to use for signing.

```cpp
void System::Security::Cryptography::DSASignatureFormatter::SetKey(SharedPtr<AsymmetricAlgorithm> key) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| key | [SharedPtr](../../../system/sharedptr/)\<[AsymmetricAlgorithm](../../asymmetricalgorithm/)\> | [DSA](../../dsa/) algorithm that holds the private key. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **key** is null. |
| InvalidCastException | If **key** is not a [DSA](../../dsa/) algorithm. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [AsymmetricAlgorithm](../../asymmetricalgorithm/)
* Class [DSASignatureFormatter](../)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)