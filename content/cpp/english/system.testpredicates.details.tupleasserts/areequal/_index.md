---
title: AreEqual()
second_title: Aspose.Slides for C++ API Reference
description: "System::TestPredicates::Details::TupleAsserts::AreEqual() function"
type: docs
weight: 1
url: /system.testpredicates.details.tupleasserts/areequal/
---
## System::TestPredicates::Details::TupleAsserts::AreEqual(const std::tuple\<AArgs...\>&, const std::tuple\<BArgs...\>&) function




```cpp
template<std::size_t,typename...,typename...> std::enable_if<Index==sizeof...(AArgs), bool>::type System::TestPredicates::Details::TupleAsserts::AreEqual(const std::tuple<AArgs...> &a, const std::tuple<BArgs...> &b)
```

## System::TestPredicates::Details::TupleAsserts::AreEqual(const std::tuple\<AArgs...\>&, const std::tuple\<BArgs...\>&) function




```cpp
template<std::size_t,typename...,typename...> std::enable_if<Index!=sizeof...(AArgs), bool>::type System::TestPredicates::Details::TupleAsserts::AreEqual(const std::tuple<AArgs...> &a, const std::tuple<BArgs...> &b)
```

## See Also

* Class [Index](../../system/index/)
* Namespace [System::TestPredicates::Details::TupleAsserts](../)
* Library [Aspose.Slides](../../)