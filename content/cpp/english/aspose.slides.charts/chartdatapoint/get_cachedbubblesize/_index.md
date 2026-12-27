---
title: get_CachedBubbleSize()
second_title: Aspose.Slides for C++ API Reference
description: Gets the cached bubble size of a chart data point. Read-only ICachedChartValue.
type: docs
weight: 326
url: /aspose.slides.charts/chartdatapoint/get_cachedbubblesize/
---
## ChartDataPoint::get_CachedBubbleSize() method


Gets the cached bubble size of a chart data point. Read-only [ICachedChartValue](../../icachedchartvalue/).

```cpp
System::SharedPtr<ICachedChartValue> Aspose::Slides::Charts::ChartDataPoint::get_CachedBubbleSize() override
```

## Remarks



```cpp
auto pres = System::MakeObject<Presentation>(u"Chart.pptx");
auto chart = System::ExplicitCast<IChart>(pres->get_Slide(0)->get_Shape(0));
for (auto&& series : chart->get_ChartData()->get_Series())
{
    // Print all cached bubble size values of the chart series.
    for (auto&& point : series->get_DataPoints())
    {
        System::Console::WriteLine(point->get_CachedBubbleSize()->ToDouble());
    }
}
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ICachedChartValue](../../icachedchartvalue/)
* Class [ChartDataPoint](../)
* Namespace [Aspose::Slides::Charts](../../)
* Library [Aspose.Slides](../../../)