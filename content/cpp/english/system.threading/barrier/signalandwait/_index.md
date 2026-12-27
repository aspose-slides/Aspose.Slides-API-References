---
title: SignalAndWait()
second_title: Aspose.Slides for C++ API Reference
description: Signals arrival and blocks until all participants arrive.
type: docs
weight: 53
url: /system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Signals arrival and blocks until all participants arrive.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## Barrier::SignalAndWait(int) method


Signals arrival and blocks until all arrive or the timeout elapses.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) in ms, or -1 to wait forever. |

### Return Value

True if the phase completed, false on timeout. On timeout the caller's arrival is rolled back.

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | if the timeout is less than -1. |


## See Also

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Slides](../../../)