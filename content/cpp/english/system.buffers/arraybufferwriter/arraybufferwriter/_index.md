---
title: ArrayBufferWriter()
second_title: Aspose.Slides for C++ API Reference
description: Creates an instance of an ArrayBufferWriter, in which data can be written to, with the default initial capacity.
type: docs
weight: 1
url: /system.buffers/arraybufferwriter/arraybufferwriter/
---
## ArrayBufferWriter::ArrayBufferWriter() constructor


Creates an instance of an [ArrayBufferWriter](../), in which data can be written to, with the default initial capacity.

```cpp
System::Buffers::ArrayBufferWriter<T>::ArrayBufferWriter()
```

## ArrayBufferWriter::ArrayBufferWriter(int32_t) constructor


Creates an instance of an [ArrayBufferWriter](../), in which data can be written to, with an initial capacity specified.

```cpp
System::Buffers::ArrayBufferWriter<T>::ArrayBufferWriter(int32_t initialCapacity)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| initialCapacity | **int32_t** | The minimum capacity with which to initialize the underlying buffer. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentException | If **initialCapacity** is not positive (i.e. less than or equal to 0). |


## See Also

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)