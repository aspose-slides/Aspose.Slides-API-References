---
title: GetEncoding()
second_title: Aspose.Slides for C++ API Reference
description: Gets the encoding associated with the specified name.
type: docs
weight: 14
url: /system.text/codepagesencodingprovider/getencoding/
---
## CodePagesEncodingProvider::GetEncoding(const String&) method


Gets the encoding associated with the specified name.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(const String &name) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| name | const [String](../../../system/string/)& | The name of the encoding to retrieve. |

### Return Value

A shared pointer to the [Encoding](../../encoding/) object associated with the specified name, or nullptr if the encoding is not supported by this provider.
## Remarks



Overrides the base class method to provide code page specific encoding resolution. 

## CodePagesEncodingProvider::GetEncoding(int) method


Gets the encoding associated with the specified code page identifier.

```cpp
EncodingPtr System::Text::CodePagesEncodingProvider::GetEncoding(int codepage) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| codepage | int | The code page identifier of the encoding to retrieve. |

### Return Value

A shared pointer to the [Encoding](../../encoding/) object associated with the specified code page, or nullptr if the encoding is not supported by this provider.
## Remarks



Overrides the base class method to provide code page specific encoding resolution. 

## See Also

* Typedef [EncodingPtr](../../../system/encodingptr/)
* Class [String](../../../system/string/)
* Class [CodePagesEncodingProvider](../)
* Namespace [System::Text](../../)
* Library [Aspose.Slides](../../../)