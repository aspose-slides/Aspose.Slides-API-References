---
title: CreateFileStreamWrapper()
second_title: Aspose.Slides for C++ API Reference
description: Creates FileStream with the specified path and creation mode.
type: docs
weight: 14
url: /aspose.slides/streamwrapperfactory/createfilestreamwrapper/
---
## StreamWrapperFactory::CreateFileStreamWrapper(System::String, System::IO::FileMode) method


Creates FileStream with the specified path and creation mode.

```cpp
System::SharedPtr<IStreamWrapper> Aspose::Slides::StreamWrapperFactory::CreateFileStreamWrapper(System::String fileName, System::IO::FileMode fileMode) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | [System::String](../../../system/string/) | The file name. |
| fileMode | [System::IO::FileMode](../../../system.io/filemode/) | The file mode. |

### Return Value

The created file stream wrapper.

## StreamWrapperFactory::CreateFileStreamWrapper(System::String, System::IO::FileMode, System::IO::FileAccess) method


Creates FileStream with the specified path, creation mode, and read/write permission.

```cpp
System::SharedPtr<IStreamWrapper> Aspose::Slides::StreamWrapperFactory::CreateFileStreamWrapper(System::String fileName, System::IO::FileMode fileMode, System::IO::FileAccess fileAccess) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| fileName | [System::String](../../../system/string/) | The file name. |
| fileMode | [System::IO::FileMode](../../../system.io/filemode/) | The file mode. |
| fileAccess | [System::IO::FileAccess](../../../system.io/fileaccess/) | The file access. |

### Return Value

The created file stream wrapper.

## See Also

* Enum [FileMode](../../../system.io/filemode/)
* Enum [FileAccess](../../../system.io/fileaccess/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [IStreamWrapper](../../istreamwrapper/)
* Class [String](../../../system/string/)
* Class [StreamWrapperFactory](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)