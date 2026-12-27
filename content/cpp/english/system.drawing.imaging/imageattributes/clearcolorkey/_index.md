---
title: ClearColorKey()
second_title: Aspose.Slides for C++ API Reference
description: Clears the color key for the specified category.
type: docs
weight: 27
url: /system.drawing.imaging/imageattributes/clearcolorkey/
---
## ImageAttributes::ClearColorKey(ColorAdjustType) method


Clears the color key for the specified category.

```cpp
void System::Drawing::Imaging::ImageAttributes::ClearColorKey(ColorAdjustType type=ColorAdjustType::Default)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| type | [ColorAdjustType](../../coloradjusttype/) | The category for which the color key is cleared. |
## Remarks



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## See Also

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Slides](../../../)