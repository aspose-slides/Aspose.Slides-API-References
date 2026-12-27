---
title: Compare()
second_title: Aspose.Slides for C++ API Reference
description: Comparison function.
type: docs
weight: 1
url: /system.collections/icomparer/compare/
---
## IComparer::Compare(const SharedPtr\<Object\>&, const SharedPtr\<Object\>&) const method


[Comparison](../../../system/comparison/) function.

```cpp
virtual int System::Collections::IComparer::Compare(const SharedPtr<Object> &x, const SharedPtr<Object> &y) const =0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| x | const [SharedPtr](../../../system/sharedptr/)\<[Object](../../../system/object/)\>& | First object to compare. |
| y | const [SharedPtr](../../../system/sharedptr/)\<[Object](../../../system/object/)\>& | Second object to compare. |

### Return Value

Negative value if **x** is less than **y**; zero if they are equal; positive value if **x** is greater than **y**.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Object](../../../system/object/)
* Class [IComparer](../)
* Namespace [System::Collections](../../)
* Library [Aspose.Slides](../../../)