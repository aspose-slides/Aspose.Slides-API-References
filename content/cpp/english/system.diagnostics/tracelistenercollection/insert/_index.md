---
title: Insert()
second_title: Aspose.Slides for C++ API Reference
description: Inserts listener at specified position.
type: docs
weight: 27
url: /system.diagnostics/tracelistenercollection/insert/
---
## TraceListenerCollection::Insert(int, const SharedPtr\<TraceListener\>&) method


Inserts listener at specified position.

```cpp
void System::Diagnostics::TraceListenerCollection::Insert(int index, const SharedPtr<TraceListener> &listener) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | [Index](../../../system/index/) to insert listener into. |
| listener | const [SharedPtr](../../../system/sharedptr/)\<[TraceListener](../../tracelistener/)\>& | Listener to insert. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **listener** is null. |
| ArgumentOutOfRangeException | If **index** is not a valid index in the list. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TraceListener](../../tracelistener/)
* Class [TraceListenerCollection](../)
* Namespace [System::Diagnostics](../../)
* Library [Aspose.Slides](../../../)