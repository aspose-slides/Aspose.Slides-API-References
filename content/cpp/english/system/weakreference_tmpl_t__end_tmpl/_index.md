---
title: WeakReference< T >
second_title: Aspose.Slides for C++ API Reference
description: Represents a weak reference, which references an object while still allowing that object to be deleted.
type: docs
weight: 1600
url: /system/weakreference_tmpl_t__end_tmpl/
---
## WeakReference\< T \> class


Represents a weak reference, which references an object while still allowing that object to be deleted.

```cpp
template<typename T>class WeakReference< T > : public System::Object
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | Type of a referenced object. |
## Methods

| Method | Description |
| --- | --- |
| virtual **bool** [Equals](../object/equals/)([ptr](../object/ptr/)) | Compares objects using C# [Object.Equals](../object/equals/) semantics. |
| static std::enable_if\<[IsSmartPtr](../issmartptr/)\<T1\>::value&&[IsSmartPtr](../issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../object/equals/)(T1 const&, T2 const&) | Compares reference type objects in C# style. |
| static std::enable_if\<\![IsSmartPtr](../issmartptr/)\<T1\>::value&&\![IsSmartPtr](../issmartptr/)\<T2\>::value, **bool**\>::type [Equals](../object/equals/)(T1 const&, T2 const&) | Compares value type objects in C# style. |
| static **bool** [Equals](../object/equals/)(**float** const&, **float** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| static **bool** [Equals](../object/equals/)(**double** const&, **double** const&) | Emulates C#-style floating point comparison where two NaNs are considered equal even though according to IEC 60559:1989 NaN is not equal to any value, including NaN. |
| virtual **bool** [FastCast](../object/fastcast/)(const Details::FastRttiBase&, void \*\*) const | For internal purposes only. |
| Detail::SmartPtrCounter \* [GetCounter](../object/getcounter/)() | Gets reference counter data structure associated with the object. |
| virtual **int32_t** [GetHashCode](../object/gethashcode/)() const | Analog of C# [Object.GetHashCode()](../object/gethashcode/) method. Enables hashing of custom objects. |
| virtual const [TypeInfo](../typeinfo/)& [GetType](../object/gettype/)() const | Gets actual type of object. Analog of C# [System.Object.GetType()](../object/gettype/) call. |
| virtual **bool** [Is](../object/is/)(const [TypeInfo](../typeinfo/)&) const | Check if object represents an instance of type described by targetType. Analog of C# 'is' operator. |
| void [Lock](../object/lock/)() | Implements C# lock() statement locking. Call directly or use [LockContext](../lockcontext/) sentry object. |
| virtual [ptr](../object/ptr/) [MemberwiseClone](../object/memberwiseclone/)() const | Analog of C# [Object.MemberwiseClone()](../object/memberwiseclone/) method. Enables cloning custom types. |
|  [Object](../object/object/)() | Creates object. Initializes all internal data structures. |
|  [Object](../object/object/)([Object](../object/) const&) | Copy constructor. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| **bool** [operator!=](./operator_not_equal/)(std::nullptr_t) const | Checks if referenced object is not null. |
| **bool** [operator!=](./operator_not_equal/)(const [WeakReference](../weakreference/)\<T\>&) const | Compares referenced object to another instance [WeakReference](../weakreference/) class. |
| [Object](../object/)& [operator=](../object/operator_equal/)([Object](../object/) const&) | Assignment operator. Doesn't copy anything, really, just initializes new object and enables copy constructing subclasses. |
| **bool** [operator==](./operator_equal_equal/)(std::nullptr_t) const | Checks if referenced object is null. |
| **bool** [operator==](./operator_equal_equal/)(const [WeakReference](../weakreference/)\<T\>&) const | Compares referenced object to another instance [WeakReference](../weakreference/) class. |
| static **bool** [ReferenceEquals](../object/referenceequals/)([ptr](../object/ptr/) const&, [ptr](../object/ptr/) const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../object/referenceequals/)(T const&, T const&) | Compares objects by reference. |
| static std::enable_if\<\![IsSmartPtr](../issmartptr/)\<T\>::value, **bool**\>::type [ReferenceEquals](../object/referenceequals/)(T const&, std::nullptr_t) | Reference-compares value type object with nullptr. |
| **bool** [ReferenceEquals](../object/referenceequals/)([String](../string/) const&, std::nullptr_t) | Specialization of [Object::ReferenceEquals](../object/referenceequals/) for case of string and nullptr. |
| **bool** [ReferenceEquals](../object/referenceequals/)([String](../string/) const&, [String](../string/) const&) | Specialization of [Object::ReferenceEquals](../object/referenceequals/) for case of strings. |
| int [RemovedSharedRefs](../object/removedsharedrefs/)(int) | Decreases shared reference count by specified value. |
| void [reset](./reset/)() |  |
| void [SetTarget](./settarget/)(const [SmartPtr](../smartptr/)\<T\>&) | Sets the object (the target) referenced by the current [WeakReference](../weakreference/) object. |
| virtual void [SetTemplateWeakPtr](../object/settemplateweakptr/)(**uint32_t**) | Set n'th template argument a weak pointer (rather than shared). Allows switching pointers in containers to weak mode. |
| int [SharedCount](../object/sharedcount/)() const | Gets current value of shared reference counter. |
| [Object](../object/) \* [SharedRefAdded](../object/sharedrefadded/)() | Increments shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| int [SharedRefRemovedSafe](../object/sharedrefremovedsafe/)() | Decrements and returns shared reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual [String](../string/) [ToString](../object/tostring/)() const | Analog of C# [Object.ToString()](../object/tostring/) method. Enables converting custom objects to string. |
| **bool** [TryGetTarget](./trygettarget/)([SmartPtr](../smartptr/)\<T\>&) const | Gets the object (the target) referenced by the current [WeakReference](../weakreference/) object. |
| static const [TypeInfo](../typeinfo/)& [Type](../object/type/)() | Implements C# typeof([System.Object](../object/)) construct. |
| void [Unlock](../object/unlock/)() | Implements C# lock() statement unlocking. Call directly or use [LockContext](../lockcontext/) sentry object. |
| Detail::SmartPtrCounter \* [WeakRefAdded](../object/weakrefadded/)() | Increments weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
|  [WeakReference](./weakreference/)() | Default constructor. |
|  [WeakReference](./weakreference/)(std::nullptr_t) | Constructor from nullptr. |
|  [WeakReference](./weakreference/)(const [SmartPtr](../smartptr/)\<T\>&) | Initializes a new instance of the [WeakReference](../weakreference/) class, referencing the specified object. |
|  [WeakReference](./weakreference/)(const [SmartPtr](../smartptr/)\<T\>&, **bool**) | Initializes a new instance of the [WeakReference](../weakreference/) class, referencing the specified object. |
| void [WeakRefRemoved](../object/weakrefremoved/)() | Decrements weak reference count. Shouldn't be called directly; instead, use smart pointers or ThisProtector. |
| virtual  [~Object](../object/~object/)() | Destroys object. Frees all internal data structures. |

## See Also

* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Slides](../../)