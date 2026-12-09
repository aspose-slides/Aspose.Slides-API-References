---
title: ILineFormat class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/ilineformat/
---


## ILineFormat class

Represents format of a line.

The ILineFormat type exposes the following members:

## Properties

| Property | Description |
| :- | :- |
| [`is_format_not_defined`](/slides/python-net/aspose.slides/ilineformat/is_format_not_defined/) | Returns true if line format is not defined (as just created, default).<br/>            Read-only **bool**. |
| [`fill_format`](/slides/python-net/aspose.slides/ilineformat/fill_format/) | Returns the fill format of a line.<br/>            Read-only [`ILineFillFormat`](/slides/python-net/aspose.slides/ilinefillformat). |
| [`sketch_format`](/slides/python-net/aspose.slides/ilineformat/sketch_format/) | Returns the sketch format of a line.<br/>            Read-only [`ISketchFormat`](/slides/python-net/aspose.slides/isketchformat). |
| [`width`](/slides/python-net/aspose.slides/ilineformat/width/) | Returns or sets the width of a line.<br/>            Read/write **float**. |
| [`dash_style`](/slides/python-net/aspose.slides/ilineformat/dash_style/) | Returns or sets the line dash style.<br/>            Read/write [`LineDashStyle`](/slides/python-net/aspose.slides/linedashstyle). |
| [`custom_dash_pattern`](/slides/python-net/aspose.slides/ilineformat/custom_dash_pattern/) | Returns or sets the custom dash pattern.<br/>            Each element represents the length of a dash or gap as a multiple of<br/>            the line width. For example, 0.5 represents 50% of the line width,<br/>            and 1.0 represents 100%.<br/>            The maximum supported value for each element is approximately 21,474.84<br/>            times the line width.<br/>            Read/write **float**[]. |
| [`cap_style`](/slides/python-net/aspose.slides/ilineformat/cap_style/) | Returns or sets the line cap style.<br/>            Read/write [`LineCapStyle`](/slides/python-net/aspose.slides/linecapstyle). |
| [`style`](/slides/python-net/aspose.slides/ilineformat/style/) | Returns or sets the line style.<br/>            Read/write [`LineStyle`](/slides/python-net/aspose.slides/linestyle). |
| [`alignment`](/slides/python-net/aspose.slides/ilineformat/alignment/) | Returns or sets the line alignment.<br/>            Read/write [`LineAlignment`](/slides/python-net/aspose.slides/linealignment). |
| [`join_style`](/slides/python-net/aspose.slides/ilineformat/join_style/) | Returns or sets the lines join style.<br/>            Read/write [`LineJoinStyle`](/slides/python-net/aspose.slides/linejoinstyle). |
| [`miter_limit`](/slides/python-net/aspose.slides/ilineformat/miter_limit/) | Returns or sets the miter limit of a line.<br/>            Read/write **float**. |
| [`begin_arrowhead_style`](/slides/python-net/aspose.slides/ilineformat/begin_arrowhead_style/) | Returns or sets the arrowhead style at the beginning of a line.<br/>            Read/write [`LineArrowheadStyle`](/slides/python-net/aspose.slides/linearrowheadstyle). |
| [`end_arrowhead_style`](/slides/python-net/aspose.slides/ilineformat/end_arrowhead_style/) | Returns or sets the arrowhead style at the end of a line.<br/>            Read/write [`LineArrowheadStyle`](/slides/python-net/aspose.slides/linearrowheadstyle). |
| [`begin_arrowhead_width`](/slides/python-net/aspose.slides/ilineformat/begin_arrowhead_width/) | Returns or sets the arrowhead width at the beginning of a line.<br/>            Read/write [`LineArrowheadWidth`](/slides/python-net/aspose.slides/linearrowheadwidth). |
| [`end_arrowhead_width`](/slides/python-net/aspose.slides/ilineformat/end_arrowhead_width/) | Returns or sets the arrowhead width at the end of a line.<br/>            Read/write [`LineArrowheadWidth`](/slides/python-net/aspose.slides/linearrowheadwidth). |
| [`begin_arrowhead_length`](/slides/python-net/aspose.slides/ilineformat/begin_arrowhead_length/) | Returns or sets the arrowhead length at the beginning of a line.<br/>            Read/write [`LineArrowheadLength`](/slides/python-net/aspose.slides/linearrowheadlength). |
| [`end_arrowhead_length`](/slides/python-net/aspose.slides/ilineformat/end_arrowhead_length/) | Returns or sets the arrowhead length at the end of a line.<br/>            Read/write [`LineArrowheadLength`](/slides/python-net/aspose.slides/linearrowheadlength). |

## Methods

| Method | Description |
| :- | :- |
| [`equals(self, line_format)`](/slides/python-net/aspose.slides/ilineformat/equals/#ilineformat) | Determines whether the two LineFormat instances are equal. |
| [`get_effective(self)`](/slides/python-net/aspose.slides/ilineformat/get_effective/#) | Gets effective line formatting data with the inheritance applied. |


### See Also
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

