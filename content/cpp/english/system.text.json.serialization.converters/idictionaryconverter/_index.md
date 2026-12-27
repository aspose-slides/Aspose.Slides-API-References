---
title: IDictionaryConverter
second_title: Aspose.Slides for C++ API Reference
description: IDictionaryConverter class
type: docs
weight: 209
url: /system.text.json.serialization.converters/idictionaryconverter/
---
## IDictionaryConverter class




```cpp
template<typename TDictionary>class IDictionaryConverter : public System::Text::Json::Serialization::JsonDictionaryConverter<TDictionary, String, System::SharedPtr<Object>>
```

## Methods

| Method | Description |
| --- | --- |
| void [ConfigureJsonTypeInfo](./configurejsontypeinfo/)([System::SharedPtr](../../system/sharedptr/)\<[Metadata::JsonTypeInfoBase](../../system.text.json.serialization.metadata/jsontypeinfobase/)\>, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>) override |  |
| **bool** [get_CanPopulate](./get_canpopulate/)() override |  |
| **bool** [OnWriteResume](./onwriteresume/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, TDictionary, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>, [WriteStack](../../system.text.json/writestack/)&) override |  |
| void [SetTemplateWeakPtr](./settemplateweakptr/)(**uint32_t**) override |  |
## See Also

* Class [JsonDictionaryConverter](../../system.text.json.serialization/jsondictionaryconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Slides](../../)