---
title: Return()
second_title: Aspose.Slides for C++ API Reference
description: Returns a previously rented buffer back to the pool.
type: docs
weight: 27
url: /system.buffers/arraypool/return/
---
## ArrayPool::Return(const ArrayPtr\<T\>&, bool) method


Returns a previously rented buffer back to the pool.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| array | const [ArrayPtr](../../../system/arrayptr/)\<T\>& | The buffer obtained previously from [Rent()](../rent/). |
| clearArray | **bool** | If true, the buffer contents are cleared before pooling. |
## Remarks



Arrays whose length does not match this pool's configuration (e.g. those that were allocated by [Rent()](../rent/) beyond m_maxArrayLength, or come from another pool) are not pooled and are simply released by the reference counting / [GC](../../../system/gc/) mechanism. 

## See Also

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)