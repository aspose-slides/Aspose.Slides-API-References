---
title: UnboxRef()
second_title: Aspose.Slides for C++ API Reference
description: Unboxes a boxed value type to a mutable reference allowing in-place modification of the boxed value. Supports both BoxedValue<T> wrappers and raw T instances.
type: docs
weight: 287
url: /system.text.json.serialization.metadata/unboxref/
---
## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>&) function


Unboxes a boxed value type to a mutable reference allowing in-place modification of the boxed value. Supports both BoxedValue\<T\> wrappers and raw T instances.

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | Value type derived from [Object](../../system/object/). |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| obj | const [SmartPtr](../../system/smartptr/)\<[Object](../../system/object/)\>& | [Object](../../system/object/) to unbox. |

### Return Value

Mutable reference to the stored value.

### Exceptions

| Exception | Description |
| --- | --- |
| [System::NullReferenceException](../../system/nullreferenceexception/) | Is thrown when **obj** is empty. |
| [System::InvalidCastException](../../system/invalidcastexception/) | Is thrown when **obj** does not represent the specified value type. |


## System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr\<Object\>&) function


Unboxes a boxed value type to a mutable reference allowing in-place modification of the boxed value. Supports BoxedValue\<T\> wrappers only, for value types not derived from [Object](../../system/object/).

```cpp
template<class T> std::enable_if<!std::is_enum<T>::value &&IsBoxable<T>::value &&!std::is_base_of<Object, T>::value, T &>::type System::Text::Json::Serialization::Metadata::UnboxRef(const SmartPtr<Object> &obj)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| T | Value type not derived from [Object](../../system/object/). |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| obj | const [SmartPtr](../../system/smartptr/)\<[Object](../../system/object/)\>& | [Object](../../system/object/) to unbox. |

### Return Value

Mutable reference to the stored value.

### Exceptions

| Exception | Description |
| --- | --- |
| [System::NullReferenceException](../../system/nullreferenceexception/) | Is thrown when **obj** is empty. |
| [System::InvalidCastException](../../system/invalidcastexception/) | Is thrown when **obj** does not represent the specified value type. |


## See Also

* Class [Object](../../system/object/)
* Class [SmartPtr](../../system/smartptr/)
* Struct [IsBoxable](../../system/isboxable/)
* Namespace [System::Text::Json::Serialization::Metadata](../)
* Library [Aspose.Slides](../../)