---
title: MailMergeDataSource
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/mailmergedatasource/
---

## MailMergeDataSource class

  Represents the data of a mail merge: an ordered collection of data sets, each of which fills one copy
  of the template.
  
  The order of the data sets defines the order of the result: the order of the slide
  groups in  IMailMergeProcessor#mergeToSinglePresentation(IPresentation,IMailMergeDataSource)
  and the order of the presentations passed to the handler in
   IMailMergeProcessor#mergeToMultiplePresentations(IPresentation,IMailMergeDataSource,MailMergedPresentationHandler).
  Use this type to build the data in code. To merge data from a CSV, XLSX, JSON or XML file,
  pass the file path or a stream to  IMailMergeProcessor instead.
  
### MailMergeDataSource {#MailMergeDataSource}

| Name | Description |
| --- | --- |
| MailMergeDataSource() | Initializes a new empty instance of the MailMergeDataSource class. Use #addDataSet to add data sets. |

 **Returns:**
MailMergeDataSource


---


### addDataSet {#addDataSet}

| Name | Description |
| --- | --- |
| addDataSet () | Creates a new empty data set and adds it to the end of the data source. |

 **Returns:**
[MailMergeDataSet](../mailmergedataset)


---


### getCount {#getCount}

| Name | Description |
| --- | --- |
| getCount () | Gets the number of data sets in the data source. |

 **Returns:**
int


---


### get_Item {#get_Item}

| Name | Description |
| --- | --- |
| get_Item (int) | Gets the data set at the specified index. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the data set. Value: The data set at the specified index. |

 **Returns:**
[MailMergeDataSet](../mailmergedataset)

 **Exception**

| Error | Condition |
| --- | --- |
 | ArgumentOutOfRangeException | index is less than zero, or equal to or greater than {@code Count}( #getCount). |


---


