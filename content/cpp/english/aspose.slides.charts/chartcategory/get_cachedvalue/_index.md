---
title: get_CachedValue()
second_title: Aspose.Slides for C++ API Reference
description: Gets the cached value of a chart category. Read-only ICachedChartValue.
type: docs
weight: 105
url: /aspose.slides.charts/chartcategory/get_cachedvalue/
---
## ChartCategory::get_CachedValue() method


Gets the cached value of a chart category. Read-only [ICachedChartValue](../../icachedchartvalue/).

```cpp
System::SharedPtr<ICachedChartValue> Aspose::Slides::Charts::ChartCategory::get_CachedValue() override
```

## Remarks



```cpp
auto pres = System::MakeObject<Presentation>(u"Chart.pptx");
auto chart = System::ExplicitCast<IChart>(pres->get_Slide(0)->get_Shape(0));

// Print all cached chart category values.
for (auto&& category : chart->get_ChartData()->get_Categories())
{
    System::Console::WriteLine(category->get_CachedValue()->ToString());
}
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ICachedChartValue](../../icachedchartvalue/)
* Class [ChartCategory](../)
* Namespace [Aspose::Slides::Charts](../../)
* Library [Aspose.Slides](../../../)