---
title: AreEqualSetImpl()
second_title: Aspose.Slides for C++ API Reference
description: "Same-type set equality: RHS Contains lookup dispatches through the element type's comparer (Object::Equals for SmartPtr). O(n) with hashing."
type: docs
weight: 14
url: /system.testpredicates.details.sharedptrasserts/areequalsetimpl/
---
## System::TestPredicates::Details::SharedPtrAsserts::AreEqualSetImpl(const SharedPtr\<System::Collections::Generic::HashSet\<T1\>\>&, const SharedPtr\<System::Collections::Generic::HashSet\<T2\>\>&, std::true_type) function


Same-type set equality: RHS Contains lookup dispatches through the element type's comparer ([Object::Equals](../../system/object/equals/) for [SmartPtr](../../system/smartptr/)). O(n) with hashing.

```cpp
template<typename T1,typename T2> bool System::TestPredicates::Details::SharedPtrAsserts::AreEqualSetImpl(const SharedPtr<System::Collections::Generic::HashSet<T1>> &lhs, const SharedPtr<System::Collections::Generic::HashSet<T2>> &rhs, std::true_type)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| lhs | const [SharedPtr](../../system/sharedptr/)\<[System::Collections::Generic::HashSet](../../system.collections.generic/hashset/)\<T1\>\>& | LHS set. |
| rhs | const [SharedPtr](../../system/sharedptr/)\<[System::Collections::Generic::HashSet](../../system.collections.generic/hashset/)\<T2\>\>& | RHS set. |

### Return Value

True iff every element of **lhs** is in **rhs**.

## System::TestPredicates::Details::SharedPtrAsserts::AreEqualSetImpl(const SharedPtr\<System::Collections::Generic::HashSet\<T1\>\>&, const SharedPtr\<System::Collections::Generic::HashSet\<T2\>\>&, std::false_type) function


Cross-type set equality (e.g. HashSet\<int32_t\> vs HashSet\<int64_t\>): for each LHS element, searches RHS for an element that is equal under [TestPredicates::AreEqual](../../system.testpredicates/areequal/) (the same element comparison used for arrays and other enumerables, so numeric cross-type equality works). O(n\*m); only reached for mixed element types, which in tests are small.

```cpp
template<typename T1,typename T2> bool System::TestPredicates::Details::SharedPtrAsserts::AreEqualSetImpl(const SharedPtr<System::Collections::Generic::HashSet<T1>> &lhs, const SharedPtr<System::Collections::Generic::HashSet<T2>> &rhs, std::false_type)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| lhs | const [SharedPtr](../../system/sharedptr/)\<[System::Collections::Generic::HashSet](../../system.collections.generic/hashset/)\<T1\>\>& | LHS set. |
| rhs | const [SharedPtr](../../system/sharedptr/)\<[System::Collections::Generic::HashSet](../../system.collections.generic/hashset/)\<T2\>\>& | RHS set. |

### Return Value

True iff every element of **lhs** has an equal match in **rhs**.

## See Also

* Typedef [SharedPtr](../../system/sharedptr/)
* Class [HashSet](../../system.collections.generic/hashset/)
* Namespace [System::TestPredicates::Details::SharedPtrAsserts](../)
* Library [Aspose.Slides](../../)