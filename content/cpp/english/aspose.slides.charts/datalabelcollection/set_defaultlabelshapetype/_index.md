---
title: set_DefaultLabelShapeType()
second_title: Aspose.Slides for C++ API Reference
description: "Sets the default shape type for data labels. Returns ShapeType::NotDefined if no shape is defined."
type: docs
weight: 105
url: /aspose.slides.charts/datalabelcollection/set_defaultlabelshapetype/
---
## DataLabelCollection::set_DefaultLabelShapeType(ShapeType) method


Sets the default shape type for data labels. Returns [ShapeType::NotDefined](../../../aspose.slides/shapetype/) if no shape is defined.

```cpp
void Aspose::Slides::Charts::DataLabelCollection::set_DefaultLabelShapeType(ShapeType value) override
```

## Remarks


Setting this property also sets the [IDataLabel::LabelShapeType](../) property for all data labels in the collection to the same value. 


```cpp
auto pres = System::MakeObject<Presentation>(u"Chart.pptx");
auto chart = System::ExplicitCast<IChart>(pres->get_Slide(0)->get_Shape(1));
auto firstSeries = chart->get_ChartData()->get_ChartSeries(0);

// Set the shape type of all data labels in the first series to Ellipse.
firstSeries->get_Labels()->set_DefaultLabelShapeType(ShapeType::Ellipse);

pres->Save(u"ChartWithEllipseLabels.pptx", SaveFormat::Pptx);
```

## See Also

* Enum [ShapeType](../../../aspose.slides/shapetype/)
* Class [DataLabelCollection](../)
* Namespace [Aspose::Slides::Charts](../../)
* Library [Aspose.Slides](../../../)