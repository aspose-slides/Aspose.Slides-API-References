---
title: Combine()
second_title: Aspose.Slides for C++ API Reference
description: Combines the specified resolvers into a single one.
type: docs
weight: 27
url: /system.text.json.serialization.metadata/jsontypeinforesolver/combine/
---
## JsonTypeInfoResolver::Combine(const System::ArrayPtr\<System::SharedPtr\<IJsonTypeInfoResolver\>\>&) method


Combines the specified resolvers into a single one.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine(const System::ArrayPtr<System::SharedPtr<IJsonTypeInfoResolver>> &resolvers)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| resolvers | const [System::ArrayPtr](../../../system/arrayptr/)\<[System::SharedPtr](../../../system/sharedptr/)\<[IJsonTypeInfoResolver](../../ijsontypeinforesolver/)\>\>& | The resolvers to combine. |

### Return Value

A resolver that queries the specified resolvers in order.

## JsonTypeInfoResolver::Combine() method


Returns an empty combined resolver.

```cpp
static System::SharedPtr<IJsonTypeInfoResolver> System::Text::Json::Serialization::Metadata::JsonTypeInfoResolver::Combine()
```


### Return Value

A resolver that always returns no metadata.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [IJsonTypeInfoResolver](../../ijsontypeinforesolver/)
* Class [JsonTypeInfoResolver](../)
* Namespace [System::Text::Json::Serialization::Metadata](../../)
* Library [Aspose.Slides](../../../)