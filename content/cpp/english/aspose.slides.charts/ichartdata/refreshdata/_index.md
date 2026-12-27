---
title: RefreshData()
second_title: Aspose.Slides for C++ API Reference
description: Refreshes the chart data by reloading it from the source workbook.
type: docs
weight: 209
url: /aspose.slides.charts/ichartdata/refreshdata/
---
## IChartData::RefreshData() method


Refreshes the chart data by reloading it from the source workbook.

```cpp
virtual void Aspose::Slides::Charts::IChartData::RefreshData()=0
```


### Exceptions

| Exception | Description |
| --- | --- |
| InvalidOperationException | Thrown when the workbook format is not supported, or when [IChartData::get_DataSourceType](../get_datasourcetype/) is [ChartDataSourceType::ExternalWorkbook](../../chartdatasourcetype/) and the external workbook cannot be accessed or loaded. |

## Remarks


If the chart uses an external workbook, the workbook must be accessible at the time of the call. 



```cpp
System::SharedPtr<Presentation> presentation = System::MakeObject<Presentation>(u"presentationWithChart.pptx");
auto chart = System::ExplicitCast<IChart>(presentation->get_Slide(0)->get_Shape(0));
chart->get_ChartData()->RefreshData();
```

## See Also

* Class [IChartData](../)
* Namespace [Aspose::Slides::Charts](../../)
* Library [Aspose.Slides](../../../)