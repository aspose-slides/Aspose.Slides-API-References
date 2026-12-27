---
title: AreEqualSet()
second_title: Aspose.Slides for C++ API Reference
description: "Order-independent HashSet equality: same count, and every element of LHS is present in RHS. Matches .NET HashSet<T>.SetEquals and is independent of the underlying unordered_set iteration order — which varies by platform, insertion sequence, and size_t width (the EMCC 32-bit-size_t failure)."
type: docs
weight: 27
url: /system.testpredicates.details.sharedptrasserts/areequalset/
---
## System::TestPredicates::Details::SharedPtrAsserts::AreEqualSet(const SharedPtr\<System::Collections::Generic::HashSet\<T1\>\>&, const SharedPtr\<System::Collections::Generic::HashSet\<T2\>\>&) function


Order-independent HashSet equality: same count, and every element of LHS is present in RHS. Matches .NET HashSet\<T\>.SetEquals and is independent of the underlying unordered_set iteration order — which varies by platform, insertion sequence, and size_t width (the EMCC 32-bit-size_t failure).

```cpp
template<typename T1,typename T2> bool System::TestPredicates::Details::SharedPtrAsserts::AreEqualSet(const SharedPtr<System::Collections::Generic::HashSet<T1>> &lhs, const SharedPtr<System::Collections::Generic::HashSet<T2>> &rhs)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| lhs | const [SharedPtr](../../system/sharedptr/)\<[System::Collections::Generic::HashSet](../../system.collections.generic/hashset/)\<T1\>\>& | LHS set. |
| rhs | const [SharedPtr](../../system/sharedptr/)\<[System::Collections::Generic::HashSet](../../system.collections.generic/hashset/)\<T2\>\>& | RHS set. |

### Return Value

True iff both sets have the same count and the same elements.

## See Also

* Typedef [SharedPtr](../../system/sharedptr/)
* Class [HashSet](../../system.collections.generic/hashset/)
* Namespace [System::TestPredicates::Details::SharedPtrAsserts](../)
* Library [Aspose.Slides](../../)