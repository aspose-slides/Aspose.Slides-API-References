---
title: ManualResetEventSlim()
second_title: Aspose.Slides for C++ API Reference
description: "Default constructor: initially not signalled, default spin count."
type: docs
weight: 1
url: /system.threading/manualreseteventslim/manualreseteventslim/
---
## ManualResetEventSlim::ManualResetEventSlim() constructor


Default constructor: initially not signalled, default spin count.

```cpp
System::Threading::ManualResetEventSlim::ManualResetEventSlim()
```

## ManualResetEventSlim::ManualResetEventSlim(bool) constructor




```cpp
System::Threading::ManualResetEventSlim::ManualResetEventSlim(bool initialState)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| initialState | **bool** | True for signalled, false for not signalled. |

## ManualResetEventSlim::ManualResetEventSlim(bool, int) constructor




```cpp
System::Threading::ManualResetEventSlim::ManualResetEventSlim(bool initialState, int spinCount)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| initialState | **bool** | True for signalled, false for not signalled. |
| spinCount | int | Number of spin iterations before blocking. |

## See Also

* Class [ManualResetEventSlim](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Slides](../../../)