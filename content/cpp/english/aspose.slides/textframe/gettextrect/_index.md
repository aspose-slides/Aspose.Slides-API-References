---
title: GetTextRect()
second_title: Aspose.Slides for C++ API Reference
description: Gets the text rectangle defined by the geometry of the parent shape.
type: docs
weight: 196
url: /aspose.slides/textframe/gettextrect/
---
## TextFrame::GetTextRect() method


Gets the text rectangle defined by the geometry of the parent shape.

```cpp
System::Drawing::RectangleF Aspose::Slides::TextFrame::GetTextRect() override
```


### Return Value

A [System::Drawing::RectangleF](../../../system.drawing/rectanglef/) that defines the text area.

### Exceptions

| Exception | Description |
| --- | --- |
| InvalidOperationException | The text frame is not associated with a geometry shape. |

## Remarks


The rectangle coordinates are relative to the top-left corner of the parent shape. 

## See Also

* Class [RectangleF](../../../system.drawing/rectanglef/)
* Class [TextFrame](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)