---
title: Interrupt()
second_title: Aspose.Slides for C++ API Reference
description: Interrupts a thread that is in the WaitSleepJoin state. If the thread is currently in the Running state, the interrupt is recorded as pending and will be delivered on the next Sleep() call. Has no effect on a thread that has not yet been started or is already Stopped. Matches .NET behavior for the Running case.
type: docs
weight: 235
url: /system.threading/thread/interrupt/
---
## Thread::Interrupt() method


Interrupts a thread that is in the WaitSleepJoin state. If the thread is currently in the Running state, the interrupt is recorded as pending and will be delivered on the next [Sleep()](../sleep/) call. Has no effect on a thread that has not yet been started or is already Stopped. Matches .NET behavior for the Running case.

```cpp
void System::Threading::Thread::Interrupt()
```

## See Also

* Class [Thread](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Slides](../../../)