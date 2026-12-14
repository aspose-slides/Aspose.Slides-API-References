---
title: SummaryZoomSectionCollection
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/summaryzoomsectioncollection/
---

## SummaryZoomSectionCollection class

 Represents a collection of Summary Zoom Section objects.
 
### addSummaryZoomSection {#addSummaryZoomSection}

| Name | Description |
| --- | --- |
| addSummaryZoomSection ([Section](../section)) | Creates new Summary Zoom Section object and add it to the collection |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| section | [Section](../section) | Section for a new Summary Zoom Section element ISection If an element for this section already exists in the collection, the existing element is returned. |

 **Returns:**
[SummaryZoomSection](../summaryzoomsection)

 **Exception**

| Error | Condition |
| --- | --- |
 | ArgumentException | Referenced section does not belong to the current presentation or does not contains any slides. |


---


### clear {#clear}

| Name | Description |
| --- | --- |
| clear () | Removes all SummaryZoomSection objects from the collection. |

 **Returns:**
void


---


### getSummarySection {#getSummarySection}

| Name | Description |
| --- | --- |
| getSummarySection ([Section](../section)) | Returns Summary Zoom Section element for the given section. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| section | [Section](../section) | Section to find ISection |

 **Returns:**
[SummaryZoomSection](../summaryzoomsection)


---


### getSyncRoot {#getSyncRoot}

| Name | Description |
| --- | --- |
| getSyncRoot () | Returns a synchronization root. Read-only Object. |

 **Returns:**
Object


---


### get_Item {#get_Item}

| Name | Description |
| --- | --- |
| get_Item (int) | Gets the element at the specified index. Read-only ISummaryZoomSection. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index. |

 **Returns:**
[SummaryZoomSection](../summaryzoomsection)


---


### indexOf {#indexOf}

| Name | Description |
| --- | --- |
| indexOf ([SummaryZoomSection](../summaryzoomsection)) | Returns an index of the specified SummaryZoomSection object. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| summaryZoomSection | [SummaryZoomSection](../summaryzoomsection) | SummaryZoomSection object to find ISummaryZoomSection. |

 **Returns:**
int


---


### isSynchronized {#isSynchronized}

| Name | Description |
| --- | --- |
| isSynchronized () | Returns a value indicating whether access to the collection is synchronized (thread-safe). Read-only boolean. |

 **Returns:**
boolean


---


### iterator {#iterator}

| Name | Description |
| --- | --- |
| iterator () | Returns an enumerator that iterates through the collection. |

 **Returns:**



---


### iteratorJava {#iteratorJava}

| Name | Description |
| --- | --- |
| iteratorJava () | Returns a java iterator for the entire collection. |

 **Returns:**



---


### removeSummaryZoomSection {#removeSummaryZoomSection}

| Name | Description |
| --- | --- |
| removeSummaryZoomSection ([Section](../section)) | Remove Summary Zoom Section object from the collection. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| section | [Section](../section) | Section for which the Summary Zoom Section element is to be removed ISection. |

 **Returns:**
void


---


### size {#size}

| Name | Description |
| --- | --- |
| size () | Gets the number of elements actually contained in the collection. Read-only int. |

 **Returns:**
int


---


