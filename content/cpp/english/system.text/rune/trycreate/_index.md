---
title: TryCreate()
second_title: Aspose.Slides for C++ API Reference
description: Attempts to create a Rune from the provided UTF-16 code unit.
type: docs
weight: 27
url: /system.text/rune/trycreate/
---
## Rune::TryCreate(char16_t, Rune&) method


Attempts to create a [Rune](../) from the provided UTF-16 code unit.

```cpp
static bool System::Text::Rune::TryCreate(char16_t ch, Rune &result)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| ch | char16_t | The code unit to convert. |
| result | [Rune](../)& | The resulting [Rune](../) if the input is not a surrogate. |

### Return Value

true if the code unit represents a valid scalar value; otherwise, false.

## Rune::TryCreate(char16_t, char16_t, Rune&) method


Attempts to create a [Rune](../) from the provided UTF-16 surrogate pair.

```cpp
static bool System::Text::Rune::TryCreate(char16_t highSurrogate, char16_t lowSurrogate, Rune &result)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| highSurrogate | char16_t | The high surrogate code unit. |
| lowSurrogate | char16_t | The low surrogate code unit. |
| result | [Rune](../)& | The resulting [Rune](../) if the input represents a valid surrogate pair. |

### Return Value

true if the input represents a well-formed UTF-16 surrogate pair; otherwise, false.

## See Also

* Struct [Rune](../)
* Namespace [System::Text](../../)
* Library [Aspose.Slides](../../../)