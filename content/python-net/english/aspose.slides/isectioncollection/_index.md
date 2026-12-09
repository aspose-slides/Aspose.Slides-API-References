---
title: ISectionCollection class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/isectioncollection/
---


## ISectionCollection class

Represents a collection of sections.

The ISectionCollection type exposes the following members:

Gets the element at the specified index.
            Read-only [`ISection`](/slides/python-net/aspose.slides/isection).

## Indexer

| Name | Description |
| :- | :- |
| [`[index]`](/slides/python-net/aspose.slides/isectioncollection/__getitem__/) | The zero-based index. |

## Methods

| Method | Description |
| :- | :- |
| [`add_section(self, name, started_from_slide)`](/slides/python-net/aspose.slides/isectioncollection/add_section/#str-islide) | Add new section started form specific slide. |
| [`add_empty_section(self, name, index)`](/slides/python-net/aspose.slides/isectioncollection/add_empty_section/#str-int) | Add empty section to specified position of the collection. |
| [`remove_section_with_slides(self, section)`](/slides/python-net/aspose.slides/isectioncollection/remove_section_with_slides/#isection) | Remove section and slides contained in the section. |
| [`remove_section(self, section)`](/slides/python-net/aspose.slides/isectioncollection/remove_section/#isection) | Remove section. Slides contained in the section will be merged into previous section. |
| [`reorder_section_with_slides(self, section, index)`](/slides/python-net/aspose.slides/isectioncollection/reorder_section_with_slides/#isection-int) | Moves section and its slides from the collection to the specified position. |
| [`append_empty_section(self, name)`](/slides/python-net/aspose.slides/isectioncollection/append_empty_section/#str) | Add empty section to the end of the collection. |
| [`index_of(self, section)`](/slides/python-net/aspose.slides/isectioncollection/index_of/#isection) | Returns an index of the specified section in the collection. |
| [`clear(self)`](/slides/python-net/aspose.slides/isectioncollection/clear/#) | Removes all sections from the collection. |


### See Also
* class [`ISection`](/slides/python-net/aspose.slides/isection)
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

