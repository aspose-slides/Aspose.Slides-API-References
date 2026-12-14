---
title: AsposeAIWebClient constructor
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides.ai/asposeaiwebclient/__init__/
weight: 10
---


## \_\_init\_\_(self) {#}
Creates an instance of the Aspose AI web client that connects to the default Aspose LLM endpoint.
            This is the client used by the parameterless [`SlidesAIAgent.__init__`](/slides/python-net/aspose.slides.ai/slidesaiagent/__init__) constructor, so creating
            it explicitly is only required when passing the client to the [`SlidesAIAgent.__init__`](/slides/python-net/aspose.slides.ai/slidesaiagent/__init__/#iaiwebclient)
            constructor directly.


```python
def __init__(self):
    ...
```



## \_\_init\_\_(self, url) {#str}
Creates an instance of the Aspose AI web client that connects to a custom endpoint URL. Use this
            overload when you have a URL provided by the Aspose.Slides team; otherwise, use the
            [`AsposeAIWebClient.__init__`](/slides/python-net/aspose.slides.ai/asposeaiwebclient/__init__) overload with the default URL.


```python
def __init__(self, url):
    ...
```


| Parameter | Type | Description |
| :- | :- | :- |
| url | **str** | Endpoint URL of the Aspose LLM, provided by the Aspose.Slides team. |

### Exceptions

| Exception | Description |
| :- | :- |
| **RuntimeError(Proxy error(ArgumentNullException))** | URL can't be None or empty. |



### See Also
* class [`AsposeAIWebClient`](/slides/python-net/aspose.slides.ai/asposeaiwebclient)
* module [`aspose.slides.ai`](/slides/python-net/aspose.slides.ai)
* library [`Aspose.Slides`](/slides/python-net)

