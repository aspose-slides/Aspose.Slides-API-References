---
title: idx_set()
second_title: Aspose.Slides for C++ API Reference
description: Sets listener at specified position.
type: docs
weight: 40
url: /system.diagnostics/tracelistenercollection/idx_set/
---
## TraceListenerCollection::idx_set(int, SharedPtr\<TraceListener\>) method


Sets listener at specified position.

```cpp
void System::Diagnostics::TraceListenerCollection::idx_set(int index, SharedPtr<TraceListener> listener) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| index | int | [Index](../../../system/index/) to set listener at. |
| listener | [SharedPtr](../../../system/sharedptr/)\<[TraceListener](../../tracelistener/)\> | Listener to set to specified position. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentNullException | If **listener** is null. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [TraceListener](../../tracelistener/)
* Class [TraceListenerCollection](../)
* Namespace [System::Diagnostics](../../)
* Library [Aspose.Slides](../../../)