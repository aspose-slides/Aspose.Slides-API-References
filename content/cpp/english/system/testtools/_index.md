---
title: TestTools
second_title: Aspose.Slides for C++ API Reference
description: Provides a set of useful methods that check some basic properties of different types and functions.
type: docs
weight: 2016
url: /system/testtools/
---
## TestTools struct


Provides a set of useful methods that check some basic properties of different types and functions.

```cpp
class TestTools
```

## Methods

| Method | Description |
| --- | --- |
| static **bool** [AssertThrows](./assertthrows/)(const std::function\<void()\>&) | Checks if function throws exception of any type. |
| static **bool** [IsEmpty](./isempty/)(const [System::String](../string/)&) | Checks if string is empty. |
| static **bool** [IsEmpty](./isempty/)(const [SharedPtr](../sharedptr/)\<T\>&) | Checks if collection is empty. |
| static auto [IsNull](./isnull/)(const T&) | Checks if specific value is null. [Version](../version/) for all types which can be compared with nullptr. |
| static **bool** [IsNull](./isnull/)(...) | Checks if specific value is null. [Version](../version/) for all other types. |
| static **bool** [IsNull](./isnull/)(const [System::String](../string/)&) | Checks if string is null. |
| static **bool** [IsNullOrEmpty](./isnullorempty/)(const [SharedPtr](../sharedptr/)\<T\>&) | Checks if collection is null or empty. |
| static **bool** [IsNullOrEmpty](./isnullorempty/)(const [System::String](../string/)&) | Checks if string is null or empty. |
## See Also

* Namespace [System](../)
* Library [Aspose.Slides](../../)