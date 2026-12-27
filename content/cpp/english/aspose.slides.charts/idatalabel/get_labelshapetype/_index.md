---
title: get_LabelShapeType()
second_title: Aspose.Slides for C++ API Reference
description: "Gets the shape type of the data label. Returns ShapeType::NotDefined if no shape is defined."
type: docs
weight: 53
url: /aspose.slides.charts/idatalabel/get_labelshapetype/
---
## IDataLabel::get_LabelShapeType() method


Gets the shape type of the data label. Returns [ShapeType::NotDefined](../../../aspose.slides/shapetype/) if no shape is defined.

```cpp
virtual ShapeType Aspose::Slides::Charts::IDataLabel::get_LabelShapeType()=0
```

## Remarks



```cpp
auto pres = System::MakeObject<Presentation>(u"Chart.pptx");
auto chart = System::ExplicitCast<IChart>(pres->get_Slide(0)->get_Shape(1));
auto firstSeries = chart->get_ChartData()->get_ChartSeries(0);

// Set the shape type of the first data label to Ellipse.
firstSeries->get_Label(0)->set_LabelShapeType(ShapeType::Ellipse);

pres->Save(u"ChartWithEllipseLabel.pptx", SaveFormat::Pptx);
```

## See Also

* Enum [ShapeType](../../../aspose.slides/shapetype/)
* Class [IDataLabel](../)
* Namespace [Aspose::Slides::Charts](../../)
* Library [Aspose.Slides](../../../)