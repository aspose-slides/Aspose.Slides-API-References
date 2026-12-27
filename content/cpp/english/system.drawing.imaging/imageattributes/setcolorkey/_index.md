---
title: SetColorKey()
second_title: Aspose.Slides for C++ API Reference
description: Sets the color range that is made transparent during rendering.
type: docs
weight: 157
url: /system.drawing.imaging/imageattributes/setcolorkey/
---
## ImageAttributes::SetColorKey(Color, Color, ColorAdjustType) method


Sets the color range that is made transparent during rendering.

```cpp
void System::Drawing::Imaging::ImageAttributes::SetColorKey(Color colorLow, Color colorHigh, ColorAdjustType type=ColorAdjustType::Default)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| colorLow | [Color](../../../system.drawing/color/) | The lowest color-key value. |
| colorHigh | [Color](../../../system.drawing/color/) | The highest color-key value. |
| type | [ColorAdjustType](../../coloradjusttype/) | The category for which the color key is set. |
## Remarks



[Color](../../../system.drawing/color/) keys are currently applied only by supported [Graphics::DrawImage](../../../system.drawing/graphics/drawimage/) overloads. Only the Default and [Bitmap](../../../system.drawing/bitmap/) adjustment categories affect image rendering. 

## See Also

* Enum [ColorAdjustType](../../coloradjusttype/)
* Class [Color](../../../system.drawing/color/)
* Class [ImageAttributes](../)
* Namespace [System::Drawing::Imaging](../../)
* Library [Aspose.Slides](../../../)