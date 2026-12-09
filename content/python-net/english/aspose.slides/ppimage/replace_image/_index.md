---
title: replace_image method
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/ppimage/replace_image/
weight: 10
---


## replace_image(self, new_image_data) {#bytes}
Replaces image data.


```python
def replace_image(self, new_image_data):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| new_image_data | **bytes** | The new image's data. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | When newImageData parameter is None. |


## replace_image(self, new_image) {#iimage}
Replaces image data. Attention: when Image is metafile - it will be rasterized. Use ReplaceImage(byte[]) instead


```python
def replace_image(self, new_image):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| new_image | [`IImage`](/slides/python-net/aspose.slides/iimage) | The new image. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | When newImage parameter is None. |


## replace_image(self, new_image) {#ippimage}
Replaces image data.


```python
def replace_image(self, new_image):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| new_image | [`IPPImage`](/slides/python-net/aspose.slides/ippimage) | The new IPPImage. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | When newImage parameter is None. |



### See Also
* class [`IImage`](/slides/python-net/aspose.slides/iimage)
* class [`IPPImage`](/slides/python-net/aspose.slides/ippimage)
* class [`PPImage`](/slides/python-net/aspose.slides/ppimage)
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

