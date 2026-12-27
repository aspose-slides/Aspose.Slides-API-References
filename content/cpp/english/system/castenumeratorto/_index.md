---
title: CastEnumeratorTo()
second_title: Aspose.Slides for C++ API Reference
description: Performs a type cast of the enumerator by explicitly casting the type of each element over which the source enumerator iterates.
type: docs
weight: 3082
url: /system/castenumeratorto/
---
## System::CastEnumeratorTo(const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>&) function


Performs a type cast of the enumerator by explicitly casting the type of each element over which the source enumerator iterates.

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| From | Type argument of enumerator to cast |
| To | Type argument of resulting enumerator |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| enumerator | const [System::SharedPtr](../sharedptr/)\<[System::Collections::Generic::IEnumerator](../../system.collections.generic/ienumerator/)\<From\>\>& | Enumerator to cast |

## See Also

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Slides](../../)