---
title: Serialize()
second_title: Aspose.Slides for C++ API Reference
description: "JsonSerializer::Serialize() method"
type: docs
weight: 14
url: /system.text.json/jsonserializer/serialize/
---
## JsonSerializer::Serialize(System::SharedPtr\<Utf8JsonWriter\>, TValue, System::SharedPtr\<Serialization::Metadata::JsonTypeInfo\<TValue\>\>) method




```cpp
template<typename TValue> static void System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<Utf8JsonWriter> writer, TValue value, System::SharedPtr<Serialization::Metadata::JsonTypeInfo<TValue>> jsonTypeInfo)
```

## JsonSerializer::Serialize(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, System::SharedPtr\<Serialization::Metadata::JsonTypeInfoBase\>) method




```cpp
static void System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<Utf8JsonWriter> writer, System::SharedPtr<Object> value, System::SharedPtr<Serialization::Metadata::JsonTypeInfoBase> jsonTypeInfo)
```

## JsonSerializer::Serialize(System::SharedPtr\<Utf8JsonWriter\>, System::SharedPtr\<Object\>, const TypeInfo&, System::SharedPtr\<Serialization::JsonSerializerContext\>) method




```cpp
static void System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<Utf8JsonWriter> writer, System::SharedPtr<Object> value, const TypeInfo &inputType, System::SharedPtr<Serialization::JsonSerializerContext> context)
```

## JsonSerializer::Serialize(System::SharedPtr\<IO::Stream\>, TValue, System::SharedPtr\<Serialization::Metadata::JsonTypeInfo\<TValue\>\>) method




```cpp
template<typename TValue> static void System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<IO::Stream> utf8Json, TValue value, System::SharedPtr<Serialization::Metadata::JsonTypeInfo<TValue>> jsonTypeInfo)
```

## JsonSerializer::Serialize(System::SharedPtr\<IO::Stream\>, System::SharedPtr\<Object\>, System::SharedPtr\<Serialization::Metadata::JsonTypeInfoBase\>) method




```cpp
static void System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<IO::Stream> utf8Json, System::SharedPtr<Object> value, System::SharedPtr<Serialization::Metadata::JsonTypeInfoBase> jsonTypeInfo)
```

## JsonSerializer::Serialize(System::SharedPtr\<IO::Stream\>, System::SharedPtr\<Object\>, const TypeInfo&, System::SharedPtr\<Serialization::JsonSerializerContext\>) method




```cpp
static void System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<IO::Stream> utf8Json, System::SharedPtr<Object> value, const TypeInfo &inputType, System::SharedPtr<Serialization::JsonSerializerContext> context)
```

## JsonSerializer::Serialize(TValue, System::SharedPtr\<Serialization::Metadata::JsonTypeInfo\<TValue\>\>) method




```cpp
template<typename TValue> static String System::Text::Json::JsonSerializer::Serialize(TValue value, System::SharedPtr<Serialization::Metadata::JsonTypeInfo<TValue>> jsonTypeInfo)
```

## JsonSerializer::Serialize(TValue, System::SharedPtr\<JsonSerializerOptions\>) method




```cpp
template<typename TValue> static String System::Text::Json::JsonSerializer::Serialize(TValue value, System::SharedPtr<JsonSerializerOptions> options)
```

## JsonSerializer::Serialize(System::SharedPtr\<Object\>, System::SharedPtr\<Serialization::Metadata::JsonTypeInfoBase\>) method




```cpp
static String System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<Object> value, System::SharedPtr<Serialization::Metadata::JsonTypeInfoBase> jsonTypeInfo)
```

## JsonSerializer::Serialize(System::SharedPtr\<Object\>, const TypeInfo&, System::SharedPtr\<Serialization::JsonSerializerContext\>) method




```cpp
static String System::Text::Json::JsonSerializer::Serialize(System::SharedPtr<Object> value, const TypeInfo &inputType, System::SharedPtr<Serialization::JsonSerializerContext> context)
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Utf8JsonWriter](../../utf8jsonwriter/)
* Class [JsonTypeInfo](../../../system.text.json.serialization.metadata/jsontypeinfo/)
* Class [JsonSerializer](../)
* Class [Object](../../../system/object/)
* Class [JsonTypeInfoBase](../../../system.text.json.serialization.metadata/jsontypeinfobase/)
* Class [TypeInfo](../../../system/typeinfo/)
* Class [JsonSerializerContext](../../../system.text.json.serialization/jsonserializercontext/)
* Class [Stream](../../../system.io/stream/)
* Class [String](../../../system/string/)
* Class [JsonSerializerOptions](../../jsonserializeroptions/)
* Namespace [System::Text::Json](../../)
* Library [Aspose.Slides](../../../)