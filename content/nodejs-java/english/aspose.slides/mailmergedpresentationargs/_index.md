---
title: MailMergedPresentationArgs
second_title: Aspose.Sildes for Node.js via Java API Reference
description: 
type: docs

url: /aspose.slides/mailmergedpresentationargs/
---

## MailMergedPresentationArgs class

 Provides information about a presentation created by
  IMailMergeProcessor#mergeToMultiplePresentations(IPresentation,IMailMergeDataSource,MailMergedPresentationHandler)
 and passed to  MailMergedPresentationHandler.
 
 Use the arguments to tell the created presentations apart, for example to give each saved
 file a unique name based on its position or on its data.
 
### getDataSet {#getDataSet}

| Name | Description |
| --- | --- |
| getDataSet () | Gets the data set that was used to fill the presentation. The presentation is already filled when the handler is called, so changes made to the data set at this point do not affect it. When the data is read from a file or a stream, the data set contains the values parsed from it. |

 **Returns:**
[MailMergeDataSet](../mailmergedataset)


---


### getIndex {#getIndex}

| Name | Description |
| --- | --- |
| getIndex () | Gets the zero-based index of the data set that was used to create the presentation. The index matches the position of the data set in the data source and the order in which the presentations are created. |

 **Returns:**
int


---


