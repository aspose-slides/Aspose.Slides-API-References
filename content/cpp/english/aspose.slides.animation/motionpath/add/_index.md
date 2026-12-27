---
title: Add()
second_title: Aspose.Slides for C++ API Reference
description: Add new command to path
type: docs
weight: 14
url: /aspose.slides.animation/motionpath/add/
---
## MotionPath::Add(MotionCommandPathType, System::ArrayPtr\<System::Drawing::PointF\>, MotionPathPointsType, bool) method


Add new command to path

```cpp
System::SharedPtr<IMotionCmdPath> Aspose::Slides::Animation::MotionPath::Add(MotionCommandPathType type, System::ArrayPtr<System::Drawing::PointF> pts, MotionPathPointsType ptsType, bool bRelativeCoord) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| type | [MotionCommandPathType](../../motioncommandpathtype/) | The type. |
| pts | [System::ArrayPtr](../../../system/arrayptr/)\<[System::Drawing::PointF](../../../system.drawing/pointf/)\> | The array of point f items. |
| ptsType | [MotionPathPointsType](../../motionpathpointstype/) | The pts type. |
| bRelativeCoord | **bool** | A value indicating whether the b relative coord flag is set. |

### Return Value

The motion cmd path.

## See Also

* Enum [MotionCommandPathType](../../motioncommandpathtype/)
* Enum [MotionPathPointsType](../../motionpathpointstype/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [IMotionCmdPath](../../imotioncmdpath/)
* Class [PointF](../../../system.drawing/pointf/)
* Class [MotionPath](../)
* Namespace [Aspose::Slides::Animation](../../)
* Library [Aspose.Slides](../../../)