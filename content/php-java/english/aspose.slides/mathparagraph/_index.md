---
title: MathParagraph
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/mathparagraph/
---

## MathParagraph class

 Mathematical paragraph that is a container for mathematical blocks (IMathBlock)
 
### MathParagraph {#MathParagraph}

| Name | Description |
| --- | --- |
| MathParagraph() | Initializes a new instance of the MathParagraph class. |

 **Returns:**
MathParagraph


---


### MathParagraph {#MathParagraph}

| Name | Description |
| --- | --- |
| MathParagraph([MathBlock](../mathblock)) | Initializes a new instance of the MathParagraph class. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| mathBlock | [MathBlock](../mathblock) | The math block. |

 **Returns:**
MathParagraph


---


### add {#add}

| Name | Description |
| --- | --- |
| add ([MathBlock](../mathblock)) | Adds IMathBlock to the end of collection. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| mathBlock | [MathBlock](../mathblock) | A mathematical block that will be added to the end of the collection |

 **Returns:**
void


---


### clear {#clear}

| Name | Description |
| --- | --- |
| clear () | Removes all elements from the collection. |

 **Returns:**
void


---


### contains {#contains}

| Name | Description |
| --- | --- |
| contains ([MathBlock](../mathblock)) | Determines whether the collection contains a specific value. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| mathBlock | [MathBlock](../mathblock) | The object to locate in the collection. |

 **Returns:**
boolean


---


### getCount {#getCount}

| Name | Description |
| --- | --- |
| getCount () | Gets the number of elements actually contained in the collection. Read-only int. |

 **Returns:**
int


---


### getJustification {#getJustification}

| Name | Description |
| --- | --- |
| getJustification () | Paragraph Justification Default value: CenteredAsGroup |

 **Returns:**
int


---


### get_Item {#get_Item}

| Name | Description |
| --- | --- |
| get_Item (int) | Gets the item at the specified index. Read-only IMathBlock. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to get Value: The block of a mathematical text. |

 **Returns:**
[MathBlock](../mathblock)


---


### indexOf {#indexOf}

| Name | Description |
| --- | --- |
| indexOf ([MathBlock](../mathblock)) | Determines the index of a specific IMathBlock in collection. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| mathBlock | [MathBlock](../mathblock) | The item to locate in the collection. |

 **Returns:**
int


---


### insert {#insert}

| Name | Description |
| --- | --- |
| insert (int, [MathBlock](../mathblock)) | Inserts IMathBlock into the collection at the specified index. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index at which an item should be inserted. |
| mathBlock | [MathBlock](../mathblock) | The IMathBlock to insert. |

 **Returns:**
void


---


### iterator {#iterator}

| Name | Description |
| --- | --- |
| iterator () |  |

 **Returns:**



---


### iteratorJava {#iteratorJava}

| Name | Description |
| --- | --- |
| iteratorJava () |  |

 **Returns:**



---


### remove {#remove}

| Name | Description |
| --- | --- |
| remove ([MathBlock](../mathblock)) | Removes the first occurrence of a specific object from the collection. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| mathBlock | [MathBlock](../mathblock) | The object to remove from the collection. |

 **Returns:**
boolean


---


### removeAt {#removeAt}

| Name | Description |
| --- | --- |
| removeAt (int) | Removes an item at the specified index of the collection. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to remove. |

 **Returns:**
void


---


### setJustification {#setJustification}

| Name | Description |
| --- | --- |
| setJustification (int) | Paragraph Justification Default value: CenteredAsGroup |

 **Returns:**
void


---


### set_Item {#set_Item}

| Name | Description |
| --- | --- |
| set_Item (int, [MathBlock](../mathblock)) | Gets the item at the specified index. Read-only IMathBlock. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index of the item to get Value: The block of a mathematical text. |

 **Returns:**
void


---


### toLatex {#toLatex}

| Name | Description |
| --- | --- |
| toLatex () | Gets mathematical equation in LaTeX format |

 **Returns:**
String


---


### writeAsMathMl {#writeAsMathMl}

| Name | Description |
| --- | --- |
| writeAsMathMl (OutputStream) | Saves content of this MathParagraph as MathML |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| stream | OutputStream | Target stream |

 **Returns:**
void


---


