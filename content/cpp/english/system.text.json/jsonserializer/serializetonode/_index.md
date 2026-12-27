---
title: SerializeToNode()
second_title: Aspose.Slides for C++ API Reference
description: "JsonSerializer::SerializeToNode() method"
type: docs
weight: 40
url: /system.text.json/jsonserializer/serializetonode/
---
## JsonSerializer::SerializeToNode(TValue, System::SharedPtr\<Serialization::Metadata::JsonTypeInfo\<TValue\>\>) method




```cpp
template<typename TValue> static System::SharedPtr<Nodes::JsonNode> System::Text::Json::JsonSerializer::SerializeToNode(TValue value, System::SharedPtr<Serialization::Metadata::JsonTypeInfo<TValue>> jsonTypeInfo)
```

## JsonSerializer::SerializeToNode(System::SharedPtr\<Object\>, System::SharedPtr\<Serialization::Metadata::JsonTypeInfoBase\>) method




```cpp
static System::SharedPtr<Nodes::JsonNode> System::Text::Json::JsonSerializer::SerializeToNode(System::SharedPtr<Object> value, System::SharedPtr<Serialization::Metadata::JsonTypeInfoBase> jsonTypeInfo)
```

## JsonSerializer::SerializeToNode(System::SharedPtr\<Object\>, const TypeInfo&, System::SharedPtr\<Serialization::JsonSerializerContext\>) method




```cpp
static System::SharedPtr<Nodes::JsonNode> System::Text::Json::JsonSerializer::SerializeToNode(System::SharedPtr<Object> value, const TypeInfo &inputType, System::SharedPtr<Serialization::JsonSerializerContext> context)
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [JsonNode](../../../system.text.json.nodes/jsonnode/)
* Class [JsonTypeInfo](../../../system.text.json.serialization.metadata/jsontypeinfo/)
* Class [JsonSerializer](../)
* Class [Object](../../../system/object/)
* Class [JsonTypeInfoBase](../../../system.text.json.serialization.metadata/jsontypeinfobase/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [JsonSerializerContext](../../../system.text.json.serialization/jsonserializercontext/)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)