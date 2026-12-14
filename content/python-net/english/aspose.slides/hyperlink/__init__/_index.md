---
title: Hyperlink constructor
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/hyperlink/__init__/
weight: 10
---


## \_\_init\_\_(self, url) {#str}
Creates an instance of a hyperlink.


```python
def __init__(self, url):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| url | **str** | Hyperlink URL. |


## \_\_init\_\_(self, slide) {#islide}
Creates an instance of a hyperlink which points to specific slide.
            Note: created hyperlink should be assigned to some object from the same presentation, otherwise link will be saved as NoAction.


```python
def __init__(self, slide):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| slide | [`ISlide`](/slides/python-net/aspose.slides/islide) | Target slide. |


## \_\_init\_\_(self, source, target_frame, tooltip, history, stop_sounds_on_click, highlight_click) {#hyperlink-str-str-bool-bool-bool}
Creates an instance of a hyperlink using another hyperlink as source, overriding secondary properties.


```python
def __init__(self, source, target_frame, tooltip, history, stop_sounds_on_click, highlight_click):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| source | [`Hyperlink`](/slides/python-net/aspose.slides/hyperlink) | Source hyperlink |
| target_frame | **str** | Target frame |
| tooltip | **str** | Tooltip text |
| history | **bool** | A value indicating whether the history flag is set. |
| stop_sounds_on_click | **bool** | A value indicating whether the stop sounds on click flag is set. |
| highlight_click | **bool** | A value indicating whether the highlight click flag is set. |



### See Also
* class [`Hyperlink`](/slides/python-net/aspose.slides/hyperlink)
* class [`ISlide`](/slides/python-net/aspose.slides/islide)
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

