---
title: get_CachedValue()
second_title: Aspose.Slides for C++ API Reference
description: Gets the cached value of a chart data point. Read-only ICachedChartValue.
type: docs
weight: 79
url: /aspose.slides.charts/ichartdatapoint/get_cachedvalue/
---
## IChartDataPoint::get_CachedValue() method


Gets the cached value of a chart data point. Read-only [ICachedChartValue](../../icachedchartvalue/).

```cpp
virtual System::SharedPtr<ICachedChartValue> Aspose::Slides::Charts::IChartDataPoint::get_CachedValue()=0
```

## Remarks



```cpp
auto pres = System::MakeObject<Presentation>(u"Chart.pptx");
auto chart = System::ExplicitCast<IChart>(pres->get_Slide(0)->get_Shape(0));
for (auto&& series : chart->get_ChartData()->get_Series())
{
    // Print all cached values of the chart series.
    for (auto&& point : series->get_DataPoints())
    {
        System::Console::WriteLine(point->get_CachedValue()->ToDouble());
    }
}
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ICachedChartValue](../../icachedchartvalue/)
* Class [IChartDataPoint](../)
* Namespace [Aspose::Slides::Charts](../../)
* Library [Aspose.Slides](../../../)