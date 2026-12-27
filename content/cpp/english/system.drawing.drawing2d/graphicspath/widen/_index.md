---
title: Widen()
second_title: Aspose.Slides for C++ API Reference
description: Replaces this path with an outline around the original path.
type: docs
weight: 404
url: /system.drawing.drawing2d/graphicspath/widen/
---
## GraphicsPath::Widen(const SharedPtr\<Pen\>&) method


Replaces this path with an outline around the original path.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Widen(const SharedPtr<Pen> &pen)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| pen | const [SharedPtr](../../../system/sharedptr/)\<[Pen](../../../system.drawing/pen/)\>& | A [Pen](../../../system.drawing/pen/) object that specifies the width between the original and the new outlines |

## GraphicsPath::Widen(const SharedPtr\<Pen\>&, const MatrixPtr&) method


Replaces this path with an outline around the original path and then applies the specified transform matrix to it.

```cpp
void System::Drawing::Drawing2D::GraphicsPath::Widen(const SharedPtr<Pen> &pen, const MatrixPtr &matrix)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| pen | const [SharedPtr](../../../system/sharedptr/)\<[Pen](../../../system.drawing/pen/)\>& | A [Pen](../../../system.drawing/pen/) object that specifies the width between the original and the new outlines |
| matrix | const [MatrixPtr](../../matrixptr/)& | The transform matrix to apply to the path after widening; if null, no transformation is applied |

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [MatrixPtr](../../matrixptr/)
* Class [Pen](../../../system.drawing/pen/)
* Class [GraphicsPath](../)
* Namespace [System::Drawing::Drawing2D](../../)
* Library [Aspose.Slides](../../../)