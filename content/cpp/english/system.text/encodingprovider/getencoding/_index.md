---
title: GetEncoding()
second_title: Aspose.Slides for C++ API Reference
description: Gets the encoding associated with the specified name.
type: docs
weight: 1
url: /system.text/encodingprovider/getencoding/
---
## EncodingProvider::GetEncoding(const String&) method


Gets the encoding associated with the specified name.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(const String &name)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| name | const [String](../../../system/string/)& | The name of the encoding to retrieve. |

### Return Value

A shared pointer to the [Encoding](../../encoding/) object associated with the specified name, or nullptr if the encoding is not supported by this provider.
## Remarks



This method is intended to be overridden in a derived class. 

## EncodingProvider::GetEncoding(int) method


Gets the encoding associated with the specified code page identifier.

```cpp
virtual EncodingPtr System::Text::EncodingProvider::GetEncoding(int codepage)=0
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| codepage | int | The code page identifier of the encoding to retrieve. |

### Return Value

A shared pointer to the [Encoding](../../encoding/) object associated with the specified code page, or nullptr if the encoding is not supported by this provider.
## Remarks



This method is intended to be overridden in a derived class. 

## See Also

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [EncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Slides](../../../)