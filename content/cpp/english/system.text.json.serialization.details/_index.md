---
title: "System::Text::Json::Serialization::Details"
second_title: Aspose.Slides for C++ API Reference
description: "System::Text::Json::Serialization::Details namespace"
type: docs
weight: 1158
url: /system.text.json.serialization.details/
---



## Functions

| Function | Description |
| --- | --- |
| **float** [GetFlushThreshold](./getflushthreshold/)() |  |
| void [ThrowDeserializeUnableToAssignNull](./throwdeserializeunabletoassignnull/)(const [TypeInfo](../system/typeinfo/)&) |  |
| void [ThrowDeserializeUnableToAssignValue](./throwdeserializeunabletoassignvalue/)(const [TypeInfo](../system/typeinfo/)&, const [TypeInfo](../system/typeinfo/)&) |  |
| void [ThrowJsonExceptionUnableToConvertValue](./throwjsonexceptionunabletoconvertvalue/)(const [TypeInfo](../system/typeinfo/)&) |  |
| T [UnboxOnRead](./unboxonread/)([System::SharedPtr](../system/sharedptr/)\<[Object](../system/object/)\>) |  |
| T [UnboxOnWrite](./unboxonwrite/)([System::SharedPtr](../system/sharedptr/)\<[Object](../system/object/)\>) |  |
| **bool** [TryReadMetadata](./tryreadmetadata/)([System::SharedPtr](../system/sharedptr/)\<[JsonConverterBase](../system.text.json.serialization/jsonconverterbase/)\>, [System::SharedPtr](../system/sharedptr/)\<[Metadata::JsonTypeInfoBase](../system.text.json.serialization.metadata/jsontypeinfobase/)\>, [Utf8JsonReader](../system.text.json/utf8jsonreader/)&, [ReadStack](../system.text.json/readstack/)&) |  |
| **bool** [IsMetadataPropertyName](./ismetadatapropertyname/)([ReadOnlySpan](../system/readonlyspan/)\<**uint8_t**\>, [System::SharedPtr](../system/sharedptr/)\<[Metadata::PolymorphicTypeResolver](../system.text.json.serialization.metadata/polymorphictyperesolver/)\>) |  |
| void [ValidateMetadataForObjectConverter](./validatemetadataforobjectconverter/)([ReadStack](../system.text.json/readstack/)&) |  |
| void [ValidateMetadataForArrayConverter](./validatemetadataforarrayconverter/)([System::SharedPtr](../system/sharedptr/)\<[JsonConverterBase](../system.text.json.serialization/jsonconverterbase/)\>, [Utf8JsonReader](../system.text.json/utf8jsonreader/)&, [ReadStack](../system.text.json/readstack/)&) |  |
| [MetadataPropertyName](../system.text.json/metadatapropertyname/) [WriteMetadataForObject](./writemetadataforobject/)([System::SharedPtr](../system/sharedptr/)\<[JsonConverterBase](../system.text.json.serialization/jsonconverterbase/)\>, [WriteStack](../system.text.json/writestack/)&, [System::SharedPtr](../system/sharedptr/)\<[Utf8JsonWriter](../system.text.json/utf8jsonwriter/)\>) |  |
| [MetadataPropertyName](../system.text.json/metadatapropertyname/) [WriteMetadataForCollection](./writemetadataforcollection/)([System::SharedPtr](../system/sharedptr/)\<[JsonConverterBase](../system.text.json.serialization/jsonconverterbase/)\>, [WriteStack](../system.text.json/writestack/)&, [System::SharedPtr](../system/sharedptr/)\<[Utf8JsonWriter](../system.text.json/utf8jsonwriter/)\>) |  |
| [System::SharedPtr](../system/sharedptr/)\<[Metadata::JsonPropertyInfoBase](../system.text.json.serialization.metadata/jsonpropertyinfobase/)\> [LookupProperty](./lookupproperty/)([System::SharedPtr](../system/sharedptr/)\<[Object](../system/object/)\>, [ReadOnlySpan](../system/readonlyspan/)\<**uint8_t**\>, [ReadStack](../system.text.json/readstack/)&, [System::SharedPtr](../system/sharedptr/)\<[JsonSerializerOptions](../system.text.json/jsonserializeroptions/)\>, **bool**&, **bool**) |  |
| [ReadOnlySpan](../system/readonlyspan/)\<**uint8_t**\> [GetPropertyName](./getpropertyname/)([ReadStack](../system.text.json/readstack/)&, [Utf8JsonReader](../system.text.json/utf8jsonreader/)&, [System::SharedPtr](../system/sharedptr/)\<[JsonSerializerOptions](../system.text.json/jsonserializeroptions/)\>, **bool**&) |  |
| void [CreateExtensionDataProperty](./createextensiondataproperty/)([System::SharedPtr](../system/sharedptr/)\<[Object](../system/object/)\>, [System::SharedPtr](../system/sharedptr/)\<[Metadata::JsonPropertyInfoBase](../system.text.json.serialization.metadata/jsonpropertyinfobase/)\>, [System::SharedPtr](../system/sharedptr/)\<[JsonSerializerOptions](../system.text.json/jsonserializeroptions/)\>) |  |
