---
title: to_jpeg method
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.lowcode/convert/to_jpeg/
weight: 20
---


## to_jpeg(pres, output_file_name) {#presentation-str}
Converts the input presentation to a set of JPEG format images.  
            If the output file name is given as "myPath/myFilename.jpeg", 
            the result will be saved as a set of "myPath/myFilename_N.jpeg" files, where N is a slide number.


```python
@staticmethod
def to_jpeg(pres, output_file_name):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| pres | [`Presentation`](/slides/python-net/aspose.slides/presentation) | The input presentation. |
| output_file_name | **str** | The output file name. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentException))** | Thrown when the argument is invalid. |


## to_jpeg(pres, output_file_name, image_size) {#presentation-str-asposeslidessize}
Converts the input presentation to a set of JPEG format images.  
            If the output file name is given as "myPath/myFilename.jpeg", 
            the result will be saved as a set of "myPath/myFilename_N.jpeg" files, where N is a slide number.


```python
@staticmethod
def to_jpeg(pres, output_file_name, image_size):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| pres | [`Presentation`](/slides/python-net/aspose.slides/presentation) | The input presentation |
| output_file_name | **str** | The output file name. |
| image_size | [`Size`](/slides/python-net/aspose.slides/size) | The size of each generated image. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentException))** | Thrown when the argument is invalid. |


## to_jpeg(pres, output_file_name, scale, options) {#presentation-str-float-asposeslidesexportirenderingoptions}
Converts the input presentation to a set of JPEG format images.  
             If the output file name is given as "myPath/myFilename.jpeg", 
             the result will be saved as a set of "myPath/myFilename_N.jpeg" files, where N is a slide number.


```python
@staticmethod
def to_jpeg(pres, output_file_name, scale, options):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| pres | [`Presentation`](/slides/python-net/aspose.slides/presentation) | The input presentation. |
| output_file_name | **str** | The output file name. |
| scale | **float** | The scaling factor applied to the output images relative to the original slide size. |
| options | [`IRenderingOptions`](/slides/python-net/aspose.slides.export/irenderingoptions) | The rendering options. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentException))** | Thrown when the argument is invalid. |



### See Also
* class [`Convert`](/slides/python-net/aspose.slides.lowcode/convert)
* class [`IRenderingOptions`](/slides/python-net/aspose.slides.export/irenderingoptions)
* class [`Presentation`](/slides/python-net/aspose.slides/presentation)
* class [`Size`](/slides/python-net/aspose.slides/size)
* module [`aspose.slides.lowcode`](/slides/python-net/aspose.slides.lowcode)
* library [`Aspose.Slides`](/slides/python-net)

