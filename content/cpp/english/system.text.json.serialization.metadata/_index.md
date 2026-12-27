---
title: "System::Text::Json::Serialization::Metadata"
second_title: Aspose.Slides for C++ API Reference
description: "System::Text::Json::Serialization::Metadata namespace"
type: docs
weight: 1171
url: /system.text.json.serialization.metadata/
---



## Classes

| Class | Description |
| --- | --- |
| [EmptyJsonTypeInfoResolver](./emptyjsontypeinforesolver/) |  |
| [IBuiltInJsonTypeInfoResolver](./ibuiltinjsontypeinforesolver/) |  |
| [IJsonTypeInfoResolver](./ijsontypeinforesolver/) |  |
| [JsonCollectionInfoValues](./jsoncollectioninfovalues/) |  |
| [JsonDerivedType](./jsonderivedtype/) |  |
| [JsonMetadataServices](./jsonmetadataservices/) |  |
| [JsonObjectInfoValues](./jsonobjectinfovalues/) |  |
| [JsonParameterInfo](./jsonparameterinfo/) |  |
| [JsonParameterInfoBase](./jsonparameterinfobase/) |  |
| [JsonParameterInfoValues](./jsonparameterinfovalues/) |  |
| [JsonPolymorphismOptions](./jsonpolymorphismoptions/) |  |
| [JsonPropertyInfo](./jsonpropertyinfo/) |  |
| [JsonPropertyInfoBase](./jsonpropertyinfobase/) |  |
| [JsonPropertyInfoValues](./jsonpropertyinfovalues/) |  |
| [JsonTypeInfo](./jsontypeinfo/) |  |
| [JsonTypeInfoBase](./jsontypeinfobase/) |  |
| [JsonTypeInfoResolver](./jsontypeinforesolver/) |  |
| [JsonTypeInfoResolverChain](./jsontypeinforesolverchain/) |  |
| [JsonTypeInfoResolverWithAddedModifiers](./jsontypeinforesolverwithaddedmodifiers/) |  |
| [PolymorphicTypeResolver](./polymorphictyperesolver/) |  |
| [PropertyRef](./propertyref/) |  |
| [PropertyRefCacheBuilder](./propertyrefcachebuilder/) |  |
## Functions

| Function | Description |
| --- | --- |
| std::enable_if\<!std::is_enum\<T\>::value&&[IsBoxable](../system/isboxable/)\<T\>::value&&std::is_base_of\<[Object](../system/object/), T\>::value, T&\>::type [UnboxRef](./unboxref/)(const [SmartPtr](../system/smartptr/)\<[Object](../system/object/)\>&) | Unboxes a boxed value type to a mutable reference allowing in-place modification of the boxed value. Supports both BoxedValue\<T\> wrappers and raw T instances. |
| std::enable_if\<!std::is_enum\<T\>::value&&[IsBoxable](../system/isboxable/)\<T\>::value&&!std::is_base_of\<[Object](../system/object/), T\>::value, T&\>::type [UnboxRef](./unboxref/)(const [SmartPtr](../system/smartptr/)\<[Object](../system/object/)\>&) | Unboxes a boxed value type to a mutable reference allowing in-place modification of the boxed value. Supports BoxedValue\<T\> wrappers only, for value types not derived from [Object](../system/object/). |
## Enums

| Enum | Description |
| --- | --- |
| [JsonTypeInfoKind](./jsontypeinfokind/) |  |
