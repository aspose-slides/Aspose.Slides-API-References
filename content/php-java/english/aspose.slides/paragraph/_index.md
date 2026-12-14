---
title: Paragraph
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/paragraph/
---

## Paragraph class

 Represents a paragraph of text.
 
### Paragraph {#Paragraph}

| Name | Description |
| --- | --- |
| Paragraph() | Initializes a new instance of the Paragraph class with default properties. |

 **Returns:**
Paragraph


---


### Paragraph {#Paragraph}

| Name | Description |
| --- | --- |
| Paragraph([Paragraph](../paragraph)) | Copy function that initializes a new instance of a Paragraph class. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| para | [Paragraph](../paragraph) | The para. |

 **Returns:**
Paragraph


---


### getEndParagraphPortionFormat {#getEndParagraphPortionFormat}

| Name | Description |
| --- | --- |
| getEndParagraphPortionFormat () | Specifies the portion properties that are to be used if another portion is inserted after the last one. |

 **Returns:**
[PortionFormat](../portionformat)


---


### getImage {#getImage}

| Name | Description |
| --- | --- |
| getImage () | Returns an image of the paragraph. |

 **Returns:**
IImage


---


### getImage {#getImage}

| Name | Description |
| --- | --- |
| getImage (float, float) | Returns an image of the paragraph with the specified scale. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| scaleX | float | The horizontal scale factor applied to the paragraph image. |
| scaleY | float | The vertical scale factor applied to the paragraph image. |

 **Returns:**
IImage


---


### getLinesCount {#getLinesCount}

| Name | Description |
| --- | --- |
| getLinesCount () | Get number of lines in a paragraph. |

 **Returns:**
int


---


### getParagraphFormat {#getParagraphFormat}

| Name | Description |
| --- | --- |
| getParagraphFormat () | Returns the formatting object for this paragraph. Read-only IParagraphFormat. The formatting object contains the formatting parameters defined for the current paragraph only, inherited data is not applied. In order to get the effective values including inherited ones use the ParagraphFormat#getEffective method. |

 **Returns:**
[ParagraphFormat](../paragraphformat)


---


### getPortions {#getPortions}

| Name | Description |
| --- | --- |
| getPortions () | Returns the collection of a text portions. Read-only IPortionCollection. |

 **Returns:**
[PortionCollection](../portioncollection)


---


### getPresentation {#getPresentation}

| Name | Description |
| --- | --- |
| getPresentation () | Returns the parent presentation of a paragraph. Read-only IPresentation. |

 **Returns:**
[Presentation](../presentation)


---


### getRect {#getRect}

| Name | Description |
| --- | --- |
| getRect () | Get coordinates of rect that bounds paragraph. The rect includes all the lines of text in paragraph, including empty ones. |

 **Returns:**
Rectangle2D.Float


---


### getSlide {#getSlide}

| Name | Description |
| --- | --- |
| getSlide () | Returns the parent slide of a paragraph. Read-only BaseSlide. |

 **Returns:**
[MasterHandoutSlide](../masterhandoutslide), [BaseSlide](../baseslide), [LayoutSlide](../layoutslide), [Slide](../slide), [MasterSlide](../masterslide), [NotesSlide](../notesslide), [MasterNotesSlide](../masternotesslide)


---


### getText {#getText}

| Name | Description |
| --- | --- |
| getText () | Gets or sets the the plain text of a paragraph. Read/write String. Value: The text. |

 **Returns:**
String


---


### joinPortionsWithSameFormatting {#joinPortionsWithSameFormatting}

| Name | Description |
| --- | --- |
| joinPortionsWithSameFormatting () | Joins runs with same formatting. |

 **Returns:**
void


---


### setEndParagraphPortionFormat {#setEndParagraphPortionFormat}

| Name | Description |
| --- | --- |
| setEndParagraphPortionFormat ([PortionFormat](../portionformat)) | Specifies the portion properties that are to be used if another portion is inserted after the last one. |

 **Returns:**
void


---


### setText {#setText}

| Name | Description |
| --- | --- |
| setText (String) | Gets or sets the the plain text of a paragraph. Read/write String. Value: The text. |

 **Returns:**
void


---


