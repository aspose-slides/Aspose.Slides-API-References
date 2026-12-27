---
title: MailMergeDataSource()
second_title: Aspose.Slides for C++ API Reference
description: "Initializes a new empty instance of the MailMergeDataSource class. Use MailMergeDataSource::AddDataSet to add data sets."
type: docs
weight: 14
url: /aspose.slides.mailmerge/mailmergedatasource/mailmergedatasource/
---
## MailMergeDataSource::MailMergeDataSource() constructor


Initializes a new empty instance of the [MailMergeDataSource](../) class. Use [MailMergeDataSource::AddDataSet](../adddataset/) to add data sets.

```cpp
Aspose::Slides::MailMerge::MailMergeDataSource::MailMergeDataSource()
```

## Remarks


** auto source = [System::MakeObject\<MailMergeDataSource\>()](../../../system/makeobject/); source-\>[AddDataSet()](../adddataset/)-\>AddText(u"title", u"Laptop X1");**

**auto mailMerge = [System::MakeObject\<MailMergeProcessor\>()](../../../system/makeobject/); auto templatePres = [System::MakeObject\<Presentation\>](../../../system/makeobject/)(u"template.pptx"); auto result = mailMerge-\>MergeToSinglePresentation(templatePres, source);**

**result-\>Save(u"catalog.pptx", SaveFormat::Pptx); **
## See Also

* Class [MailMergeDataSource](../)
* Namespace [Aspose::Slides::MailMerge](../../)
* Library [Aspose.Slides](../../../)