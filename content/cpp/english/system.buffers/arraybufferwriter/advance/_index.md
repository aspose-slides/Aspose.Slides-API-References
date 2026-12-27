---
title: Advance()
second_title: Aspose.Slides for C++ API Reference
description: Notifies the writer that count amount of data was written to the output Span/Memory.
type: docs
weight: 105
url: /system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance(int32_t) method


Notifies the writer that **count** amount of data was written to the output Span/Memory.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| count | **int32_t** | The number of elements that were written. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentException | If **count** is negative. |
| InvalidOperationException | If attempting to advance past the end of the underlying buffer. |

## Remarks



You must request a new buffer after calling Advance to continue writing more data and cannot write to a previously acquired buffer. 

## See Also

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)