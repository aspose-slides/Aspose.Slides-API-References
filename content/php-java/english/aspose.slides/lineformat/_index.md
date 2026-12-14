---
title: LineFormat
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/lineformat/
---

## LineFormat class

 Represents format of a line.
 
### equals {#equals}

| Name | Description |
| --- | --- |
| equals (Object) |  |

 **Returns:**
boolean


---


### equals {#equals}

| Name | Description |
| --- | --- |
| equals ([LineFormat](../lineformat)) | Determines whether the two LineFormat instances are equal. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| lineFormat | [LineFormat](../lineformat) | The LineFormat to compare with the current LineFormat. |

 **Returns:**
boolean


---


### getAlignment {#getAlignment}

| Name | Description |
| --- | --- |
| getAlignment () | Returns or sets the line alignment. Read/write LineAlignment. |

 **Returns:**
byte


---


### getBeginArrowheadLength {#getBeginArrowheadLength}

| Name | Description |
| --- | --- |
| getBeginArrowheadLength () | Returns or sets the arrowhead length at the beginning of a line. Read/write LineArrowheadLength. |

 **Returns:**
byte


---


### getBeginArrowheadStyle {#getBeginArrowheadStyle}

| Name | Description |
| --- | --- |
| getBeginArrowheadStyle () | Returns or sets the arrowhead style at the beginning of a line. Read/write LineArrowheadStyle. |

 **Returns:**
byte


---


### getBeginArrowheadWidth {#getBeginArrowheadWidth}

| Name | Description |
| --- | --- |
| getBeginArrowheadWidth () | Returns or sets the arrowhead width at the beginning of a line. Read/write LineArrowheadWidth. |

 **Returns:**
byte


---


### getCapStyle {#getCapStyle}

| Name | Description |
| --- | --- |
| getCapStyle () | Returns or sets the line cap style. Read/write LineCapStyle. |

 **Returns:**
byte


---


### getCustomDashPattern {#getCustomDashPattern}

| Name | Description |
| --- | --- |
| getCustomDashPattern () | Returns or sets the custom dash pattern. Each element represents the length of a dash or gap as a multiple of the line width. For example, 0.5 represents 50% of the line width, and 1.0 represents 100%. The maximum supported value for each element is approximately 21,474.84 times the line width. Read/write float[]. |

 **Returns:**
float

 **Exception**

| Error | Condition |
| --- | --- |
 | ArgumentOutOfRangeException | An element of the assigned array is negative or non-finite, or its value exceeds Integer#MAX_VALUE after conversion to thousandths of a percent. |


---


### getDashStyle {#getDashStyle}

| Name | Description |
| --- | --- |
| getDashStyle () | Returns or sets the line dash style. Read/write LineDashStyle. |

 **Returns:**
byte


---


### getEffective {#getEffective}

| Name | Description |
| --- | --- |
| getEffective () | Gets effective line formatting data with the inheritance applied. |

 **Returns:**
LineFormatEffectiveData


---


### getEndArrowheadLength {#getEndArrowheadLength}

| Name | Description |
| --- | --- |
| getEndArrowheadLength () | Returns or sets the arrowhead length at the end of a line. Read/write LineArrowheadLength. |

 **Returns:**
byte


---


### getEndArrowheadStyle {#getEndArrowheadStyle}

| Name | Description |
| --- | --- |
| getEndArrowheadStyle () | Returns or sets the arrowhead style at the end of a line. Read/write LineArrowheadStyle. |

 **Returns:**
byte


---


### getEndArrowheadWidth {#getEndArrowheadWidth}

| Name | Description |
| --- | --- |
| getEndArrowheadWidth () | Returns or sets the arrowhead width at the end of a line. Read/write LineArrowheadWidth. |

 **Returns:**
byte


---


### getFillFormat {#getFillFormat}

| Name | Description |
| --- | --- |
| getFillFormat () | Returns the fill format of a line. Read-only ILineFillFormat. |

 **Returns:**
[LineFillFormat](../linefillformat)


---


### getJoinStyle {#getJoinStyle}

| Name | Description |
| --- | --- |
| getJoinStyle () | Returns or sets the lines join style. Read/write LineJoinStyle. |

 **Returns:**
byte


---


### getMiterLimit {#getMiterLimit}

| Name | Description |
| --- | --- |
| getMiterLimit () | Returns or sets the miter limit of a line. Read/write float. |

 **Returns:**
float


---


### getSketchFormat {#getSketchFormat}

| Name | Description |
| --- | --- |
| getSketchFormat () | Returns the sketch format of a line. Read-only ILineFillFormat. |

 **Returns:**
[SketchFormat](../sketchformat)


---


### getStyle {#getStyle}

| Name | Description |
| --- | --- |
| getStyle () | Returns or sets the line style. Read/write LineStyle. |

 **Returns:**
byte


---


### getVersion {#getVersion}

| Name | Description |
| --- | --- |
| getVersion () |  |

 **Returns:**
long


---


### getWidth {#getWidth}

| Name | Description |
| --- | --- |
| getWidth () | Returns or sets the width of a line. Read/write double. |

 **Returns:**
double


---


### isFormatNotDefined {#isFormatNotDefined}

| Name | Description |
| --- | --- |
| isFormatNotDefined () | Returns true if line format is not defined (as just created, default). Read-only boolean. |

 **Returns:**
boolean


---


### setAlignment {#setAlignment}

| Name | Description |
| --- | --- |
| setAlignment (byte) | Returns or sets the line alignment. Read/write LineAlignment. |

 **Returns:**
void


---


### setBeginArrowheadLength {#setBeginArrowheadLength}

| Name | Description |
| --- | --- |
| setBeginArrowheadLength (byte) | Returns or sets the arrowhead length at the beginning of a line. Read/write LineArrowheadLength. |

 **Returns:**
void


---


### setBeginArrowheadStyle {#setBeginArrowheadStyle}

| Name | Description |
| --- | --- |
| setBeginArrowheadStyle (byte) | Returns or sets the arrowhead style at the beginning of a line. Read/write LineArrowheadStyle. |

 **Returns:**
void


---


### setBeginArrowheadWidth {#setBeginArrowheadWidth}

| Name | Description |
| --- | --- |
| setBeginArrowheadWidth (byte) | Returns or sets the arrowhead width at the beginning of a line. Read/write LineArrowheadWidth. |

 **Returns:**
void


---


### setCapStyle {#setCapStyle}

| Name | Description |
| --- | --- |
| setCapStyle (byte) | Returns or sets the line cap style. Read/write LineCapStyle. |

 **Returns:**
void


---


### setCustomDashPattern {#setCustomDashPattern}

| Name | Description |
| --- | --- |
| setCustomDashPattern (float[]) | Returns or sets the custom dash pattern. Each element represents the length of a dash or gap as a multiple of the line width. For example, 0.5 represents 50% of the line width, and 1.0 represents 100%. The maximum supported value for each element is approximately 21,474.84 times the line width. Read/write float[]. |

 **Returns:**
void

 **Exception**

| Error | Condition |
| --- | --- |
 | ArgumentOutOfRangeException | An element of the assigned array is negative or non-finite, or its value exceeds Integer#MAX_VALUE after conversion to thousandths of a percent. |


---


### setDashStyle {#setDashStyle}

| Name | Description |
| --- | --- |
| setDashStyle (byte) | Returns or sets the line dash style. Read/write LineDashStyle. |

 **Returns:**
void


---


### setEndArrowheadLength {#setEndArrowheadLength}

| Name | Description |
| --- | --- |
| setEndArrowheadLength (byte) | Returns or sets the arrowhead length at the end of a line. Read/write LineArrowheadLength. |

 **Returns:**
void


---


### setEndArrowheadStyle {#setEndArrowheadStyle}

| Name | Description |
| --- | --- |
| setEndArrowheadStyle (byte) | Returns or sets the arrowhead style at the end of a line. Read/write LineArrowheadStyle. |

 **Returns:**
void


---


### setEndArrowheadWidth {#setEndArrowheadWidth}

| Name | Description |
| --- | --- |
| setEndArrowheadWidth (byte) | Returns or sets the arrowhead width at the end of a line. Read/write LineArrowheadWidth. |

 **Returns:**
void


---


### setJoinStyle {#setJoinStyle}

| Name | Description |
| --- | --- |
| setJoinStyle (byte) | Returns or sets the lines join style. Read/write LineJoinStyle. |

 **Returns:**
void


---


### setMiterLimit {#setMiterLimit}

| Name | Description |
| --- | --- |
| setMiterLimit (float) | Returns or sets the miter limit of a line. Read/write float. |

 **Returns:**
void


---


### setStyle {#setStyle}

| Name | Description |
| --- | --- |
| setStyle (byte) | Returns or sets the line style. Read/write LineStyle. |

 **Returns:**
void


---


### setWidth {#setWidth}

| Name | Description |
| --- | --- |
| setWidth (double) | Returns or sets the width of a line. Read/write double. |

 **Returns:**
void


---


