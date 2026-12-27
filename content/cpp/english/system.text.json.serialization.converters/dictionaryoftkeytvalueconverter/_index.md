---
title: DictionaryOfTKeyTValueConverter
second_title: Aspose.Slides for C++ API Reference
description: DictionaryOfTKeyTValueConverter class
type: docs
weight: 144
url: /system.text.json.serialization.converters/dictionaryoftkeytvalueconverter/
---
## DictionaryOfTKeyTValueConverter class




```cpp
template<typename TCollection,typename TKey,typename TValue>class DictionaryOfTKeyTValueConverter : public System::Text::Json::Serialization::Converters::DictionaryDefaultConverter<TCollection, TKey, TValue>
```

## Methods

| Method | Description |
| --- | --- |
| **bool** [get_CanHaveMetadata](../dictionarydefaultconverter/get_canhavemetadata/)() override |  |
| **bool** [get_CanPopulate](./get_canpopulate/)() override |  |
| **bool** [OnWriteResume](./onwriteresume/)([System::SharedPtr](../../system/sharedptr/)\<[Utf8JsonWriter](../../system.text.json/utf8jsonwriter/)\>, TCollection, [System::SharedPtr](../../system/sharedptr/)\<[JsonSerializerOptions](../../system.text.json/jsonserializeroptions/)\>, [WriteStack](../../system.text.json/writestack/)&) override |  |
| void [SetTemplateWeakPtr](./settemplateweakptr/)(**uint32_t**) override |  |
## See Also

* Class [DictionaryDefaultConverter](../dictionarydefaultconverter/)
* Namespace [System::Text::Json::Serialization::Converters](../)
* Library [Aspose.Slides](../../)