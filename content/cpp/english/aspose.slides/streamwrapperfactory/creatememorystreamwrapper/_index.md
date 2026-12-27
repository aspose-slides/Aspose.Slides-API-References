---
title: CreateMemoryStreamWrapper()
second_title: Aspose.Slides for C++ API Reference
description: Creates MemoryStream wrapper.
type: docs
weight: 1
url: /aspose.slides/streamwrapperfactory/creatememorystreamwrapper/
---
## StreamWrapperFactory::CreateMemoryStreamWrapper() method


Creates MemoryStream wrapper.

```cpp
System::SharedPtr<IStreamWrapper> Aspose::Slides::StreamWrapperFactory::CreateMemoryStreamWrapper() override
```


### Return Value

The created memory stream wrapper.

## StreamWrapperFactory::CreateMemoryStreamWrapper(System::ArrayPtr\<uint8_t\>) method


Creates MemoryStream wrapper based on the specified byte array.

```cpp
System::SharedPtr<IStreamWrapper> Aspose::Slides::StreamWrapperFactory::CreateMemoryStreamWrapper(System::ArrayPtr<uint8_t> buffer) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| buffer | [System::ArrayPtr](../../../system/arrayptr/)\<**uint8_t**\> | The buffer. |

### Return Value

The created memory stream wrapper.

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [IStreamWrapper](../../istreamwrapper/)
* Class [StreamWrapperFactory](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)