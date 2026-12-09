---
title: CommentCollection class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/commentcollection/
---


## CommentCollection class

Represents a collection of comments of one author.

The CommentCollection type exposes the following members:

Gets the element at the specified index.
            Read-only [`Comment`](/slides/python-net/aspose.slides/comment).

## Indexer

| Name | Description |
| :- | :- |
| [`[index]`](/slides/python-net/aspose.slides/commentcollection/__getitem__/) | The zero-based index. |

## Methods

| Method | Description |
| :- | :- |
| [`to_array(self)`](/slides/python-net/aspose.slides/commentcollection/to_array/#) | Creates and returns an array with all comments. |
| [`to_array(self, start_index, count)`](/slides/python-net/aspose.slides/commentcollection/to_array/#int-int) | Creates and returns an array with all comments from the specified range. |
| [`add_comment(self, text, slide, position, creation_time)`](/slides/python-net/aspose.slides/commentcollection/add_comment/#str-islide-asposeslidespointf-datetime) | Add new comment at the end of a collection. |
| [`add_modern_comment(self, text, slide, shape, position, creation_time)`](/slides/python-net/aspose.slides/commentcollection/add_modern_comment/#str-islide-ishape-asposeslidespointf-datetime) | Add new modern comment at the end of a collection. |
| [`insert_comment(self, index, text, slide, position, creation_time)`](/slides/python-net/aspose.slides/commentcollection/insert_comment/#int-str-islide-asposeslidespointf-datetime) | Insert new comment to a collection at the specified index. |
| [`insert_modern_comment(self, index, text, slide, shape, position, creation_time)`](/slides/python-net/aspose.slides/commentcollection/insert_modern_comment/#int-str-islide-ishape-asposeslidespointf-datetime) | Insert new modern comment to a collection at the specified index. |
| [`remove_at(self, index)`](/slides/python-net/aspose.slides/commentcollection/remove_at/#int) | Removes the element at the specified index in a collection. |
| [`remove(self, comment)`](/slides/python-net/aspose.slides/commentcollection/remove/#icomment) | Removes the first occurrence of the specified comment in a collection. |
| [`clear(self)`](/slides/python-net/aspose.slides/commentcollection/clear/#) | Removes all comments from a collection. |
| [`find_comment_by_idx(self, idx)`](/slides/python-net/aspose.slides/commentcollection/find_comment_by_idx/#int) | Finds a comment in the collection by index. |


### See Also
* class [`Comment`](/slides/python-net/aspose.slides/comment)
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

