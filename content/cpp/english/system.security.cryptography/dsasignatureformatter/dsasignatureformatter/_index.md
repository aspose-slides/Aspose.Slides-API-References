---
title: DSASignatureFormatter()
second_title: Aspose.Slides for C++ API Reference
description: Constructor.
type: docs
weight: 1
url: /system.security.cryptography/dsasignatureformatter/dsasignatureformatter/
---
## DSASignatureFormatter::DSASignatureFormatter() constructor


Constructor.

```cpp
System::Security::Cryptography::DSASignatureFormatter::DSASignatureFormatter()
```

## DSASignatureFormatter::DSASignatureFormatter(const SharedPtr\<AsymmetricAlgorithm\>&) constructor


Constructor.

```cpp
System::Security::Cryptography::DSASignatureFormatter::DSASignatureFormatter(const SharedPtr<AsymmetricAlgorithm> &key)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| key | const [SharedPtr](../../../system/sharedptr/)\<[AsymmetricAlgorithm](../../asymmetricalgorithm/)\>& | [DSA](../../dsa/) algorithm that holds the private key. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **key** is null. |
| InvalidCastException | If **key** is not a [DSA](../../dsa/) algorithm. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [DSASignatureFormatter](../)
* Class [AsymmetricAlgorithm](../../asymmetricalgorithm/)
* Namespace [System::Security::Cryptography](../../)
* Library [Aspose.Slides](../../../)