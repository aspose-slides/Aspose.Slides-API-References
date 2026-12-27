---
title: StandardFormat()
second_title: Aspose.Slides for C++ API Reference
description: Constructs a default StandardFormat that represents the default format.
type: docs
weight: 1
url: /system.buffers/standardformat/standardformat/
---
## StandardFormat::StandardFormat() constructor


Constructs a default [StandardFormat](../) that represents the default format.

```cpp
System::Buffers::StandardFormat::StandardFormat() noexcept
```

## StandardFormat::StandardFormat(char_t) constructor


Constructs a [StandardFormat](../) with the specified format symbol and no precision.

```cpp
System::Buffers::StandardFormat::StandardFormat(char_t symbol)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| symbol | char_t | A single character that identifies a standard format specifier. |

## StandardFormat::StandardFormat(char_t, uint8_t) constructor


Constructs a [StandardFormat](../) with the specified format symbol and precision.

```cpp
System::Buffers::StandardFormat::StandardFormat(char_t symbol, uint8_t precision)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| symbol | char_t | A single character that identifies a standard format specifier. |
| precision | **uint8_t** | The number of digits to use, or NoPrecision to indicate no precision. |

### Exceptions

| Exception | Description |
| --- | --- |
| ArgumentOutOfRangeException | if **precision** is neither NoPrecision nor in the range \[0, 99\]. |


## See Also

* Class [StandardFormat](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Slides](../../../)