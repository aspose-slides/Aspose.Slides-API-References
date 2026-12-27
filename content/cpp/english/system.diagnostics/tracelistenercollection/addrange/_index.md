---
title: AddRange()
second_title: Aspose.Slides for C++ API Reference
description: Adds array of listeners to the end of the list.
type: docs
weight: 53
url: /system.diagnostics/tracelistenercollection/addrange/
---
## TraceListenerCollection::AddRange(const ArrayPtr\<SharedPtr\<TraceListener\>\>&) method


Adds array of listeners to the end of the list.

```cpp
void System::Diagnostics::TraceListenerCollection::AddRange(const ArrayPtr<SharedPtr<TraceListener>> &value)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| value | const [ArrayPtr](../../../system/arrayptr/)\<[SharedPtr](../../../system/sharedptr/)\<[TraceListener](../../tracelistener/)\>\>& | Listeners to add. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **value** or any of its elements is null. |


## TraceListenerCollection::AddRange(const SharedPtr\<TraceListenerCollection\>&) method


Adds contents of another listener collection to the end of the list.

```cpp
void System::Diagnostics::TraceListenerCollection::AddRange(const SharedPtr<TraceListenerCollection> &value)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| value | const [SharedPtr](../../../system/sharedptr/)\<[TraceListenerCollection](../)\>& | Collection whose listeners are added. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **value** is null. |


## See Also

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TraceListener](../../tracelistener/)
* Class [TraceListenerCollection](../)
* Namespace [System::Diagnostics](../../)
* Library [Aspose.Slides](../../../)