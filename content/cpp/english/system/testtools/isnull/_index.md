---
title: IsNull()
second_title: Aspose.Slides for C++ API Reference
description: Checks if specific value is null. Version for all types which can be compared with nullptr.
type: docs
weight: 1
url: /system/testtools/isnull/
---
## TestTools::IsNull(const T&) method


Checks if specific value is null. [Version](../../version/) for all types which can be compared with nullptr.

```cpp
template<typename T> static auto System::TestTools::IsNull(const T &obj) -> decltype(obj==nullptr)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | Type of value being checked. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| obj | const T& | Value to check for null. |

### Return Value

Result of obj's comparation with nullptr

## TestTools::IsNull(...) method


Checks if specific value is null. [Version](../../version/) for all other types.

```cpp
static bool System::TestTools::IsNull(...)
```


### Return Value

Always returns false.

## TestTools::IsNull(const System::String&) method


Checks if string is null.

```cpp
static bool System::TestTools::IsNull(const System::String &str)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| str | const [System::String](../../string/)& | [String](../../string/) to check. |

### Return Value

True if string is considered null, false otherwise.

## See Also

* Class [String](../../string/)
* Struct [TestTools](../)
* Namespace [System](../../)
* Library [Aspose.Slides](../../../)