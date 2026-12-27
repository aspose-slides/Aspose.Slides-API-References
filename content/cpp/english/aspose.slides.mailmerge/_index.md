---
title: "Aspose::Slides::MailMerge"
second_title: Aspose.Slides for C++ API Reference
description: "Aspose::Slides::MailMerge namespace"
type: docs
weight: 157
url: /aspose.slides.mailmerge/
---



## Classes

| Class | Description |
| --- | --- |
| [IMailMergeDataSet](./imailmergedataset/) | Represents a single data set of a mail merge: a collection of named text values that fill the placeholders of one copy of the template. Depending on the merge mode, one data set produces either a separate presentation or a group of slides in a single presentation. |
| [IMailMergeDataSource](./imailmergedatasource/) | Represents the data of a mail merge: an ordered collection of data sets, each of which fills one copy of the template. |
| [IMailMergedPresentationArgs](./imailmergedpresentationargs/) | Provides information about a presentation created by [IMailMergeProcessor::MergeToMultiplePresentations(IPresentation, IMailMergeDataSource, MailMergedPresentationHandler)](../) and passed to [MailMergedPresentationHandler](./mailmergedpresentationhandler/). |
| [IMailMergeProcessor](./imailmergeprocessor/) | Performs a mail merge: fills the placeholders of a template presentation with data and creates either a single presentation with the template slides repeated for every data set, or a separate presentation for every data set. |
| [MailMergeDataSet](./mailmergedataset/) | Represents a single data set of a mail merge: a collection of named text values that fill the placeholders of one copy of the template. Depending on the merge mode, one data set produces either a separate presentation or a group of slides in a single presentation. |
| [MailMergeDataSource](./mailmergedatasource/) | Represents the data of a mail merge: an ordered collection of data sets, each of which fills one copy of the template. |
| [MailMergedPresentationArgs](./mailmergedpresentationargs/) | Provides information about a presentation created by [IMailMergeProcessor::MergeToMultiplePresentations(IPresentation, IMailMergeDataSource, MailMergedPresentationHandler)](../) and passed to [MailMergedPresentationHandler](./mailmergedpresentationhandler/). |
| [MailMergeProcessor](./mailmergeprocessor/) | Performs a mail merge: fills the placeholders of a template presentation with data and creates either a single presentation with the template slides repeated for every data set, or a separate presentation for every data set. |
## Typedefs

| Typedef | Description |
| --- | --- |
| [MailMergedPresentationHandler](./mailmergedpresentationhandler/) | Represents the method that receives each presentation created by [IMailMergeProcessor::MergeToMultiplePresentations(IPresentation, IMailMergeDataSource, MailMergedPresentationHandler)](../). The handler is called once for every data set, after the presentation is filled with its data. |
