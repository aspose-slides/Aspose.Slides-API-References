---
title: GetEnumeratorOrNull()
second_title: Aspose.Slides for C++ API Reference
description: "TestCompare::GetEnumeratorOrNull() method"
type: docs
weight: 14
url: /system/testcompare/getenumeratorornull/
---
## TestCompare::GetEnumeratorOrNull(const T&) method




```cpp
template<typename T> static std::enable_if_t<IsEnumerable<T>::value, typename IsEnumerable<T>::EnumeratorType> System::TestCompare::GetEnumeratorOrNull(const T &obj)
```

## TestCompare::GetEnumeratorOrNull(const T&) method




```cpp
template<typename T> static std::enable_if_t<!IsEnumerable<T>::value, System::Collections::Generic::IEnumerator<int> *> System::TestCompare::GetEnumeratorOrNull(const T &)
```

## See Also

* Class [IEnumerator](../../../system.collections.generic/ienumerator/)
* Struct [TestCompare](../)
* Namespace [System](../../)
* Library [Aspose.Slides](../../../)