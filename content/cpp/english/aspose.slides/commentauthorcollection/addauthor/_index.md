---
title: AddAuthor()
second_title: Aspose.Slides for C++ API Reference
description: Add new author at the end of a collection.
type: docs
weight: 53
url: /aspose.slides/commentauthorcollection/addauthor/
---
## CommentAuthorCollection::AddAuthor(System::String, System::String) method


Add new author at the end of a collection.

```cpp
System::SharedPtr<ICommentAuthor> Aspose::Slides::CommentAuthorCollection::AddAuthor(System::String name, System::String initials) override
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| name | [System::String](../../../system/string/) | Name of a new author. |
| initials | [System::String](../../../system/string/) | Initials of a new author. |

### Return Value

New [ICommentAuthor](../../icommentauthor/) object.

### Exceptions

| Exception | Description |
| --- | --- |
| [Aspose::Slides::PptxEditException](../../pptxeditexception/) | Thrown if author with the same name and initials is already added. |


## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ICommentAuthor](../../icommentauthor/)
* Class [String](../../../system/string/)
* Class [CommentAuthorCollection](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)