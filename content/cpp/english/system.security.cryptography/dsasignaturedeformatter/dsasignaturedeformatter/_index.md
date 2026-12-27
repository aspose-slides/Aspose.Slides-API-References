---
title: DSASignatureDeformatter()
second_title: Aspose.Slides for C++ API Reference
description: Constructor.
type: docs
weight: 1
url: /system.security.cryptography/dsasignaturedeformatter/dsasignaturedeformatter/
---
## DSASignatureDeformatter::DSASignatureDeformatter() constructor


Constructor.

```cpp
System::Security::Cryptography::DSASignatureDeformatter::DSASignatureDeformatter()
```

## DSASignatureDeformatter::DSASignatureDeformatter(const SharedPtr\<AsymmetricAlgorithm\>&) constructor


Constructor.

```cpp
System::Security::Cryptography::DSASignatureDeformatter::DSASignatureDeformatter(const SharedPtr<AsymmetricAlgorithm> &key)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| key | const [SharedPtr](../../../system/sharedptr/)\<[AsymmetricAlgorithm](../../asymmetricalgorithm/)\>& | [DSA](../../dsa/) algorithm that holds the public key. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **key** is null. |
| InvalidCastException | If **key** is not a [DSA](../../dsa/) algorithm. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSASignatureDeformatter](../)
* Class [AsymmetricAlgorithm](../../asymmetricalgorithm/)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)