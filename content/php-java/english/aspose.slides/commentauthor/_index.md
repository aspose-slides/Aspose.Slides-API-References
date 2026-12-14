---
title: CommentAuthor
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/commentauthor/
---

## CommentAuthor class

 Represents an author of comments.
 
### getComments {#getComments}

| Name | Description |
| --- | --- |
| getComments () | Returns the collection of comments made by this author. Read-only ICommentCollection. |

 **Returns:**
[CommentCollection](../commentcollection)


---


### getInitials {#getInitials}

| Name | Description |
| --- | --- |
| getInitials () | Gets or sets the author's initials. Read/write String. |

 **Returns:**
String

 **Exception**

| Error | Condition |
| --- | --- |
 | PptxEditException | Thrown when an author with the supplied initials and the current name already exists in the collection. |


---


### getName {#getName}

| Name | Description |
| --- | --- |
| getName () | Gets or sets the author's name. Read/write String. |

 **Returns:**
String

 **Exception**

| Error | Condition |
| --- | --- |
 | PptxEditException | Thrown when an author with the supplied name and the current initials already exists in the collection. |


---


### remove {#remove}

| Name | Description |
| --- | --- |
| remove () | Removes the author from the parent collection. |

 **Returns:**
void

 **Exception**

| Error | Condition |
| --- | --- |
 | PptxEditException | Thrown if author is already removed. |


---


### setInitials {#setInitials}

| Name | Description |
| --- | --- |
| setInitials (String) | Gets or sets the author's initials. Read/write String. |

 **Returns:**
void

 **Exception**

| Error | Condition |
| --- | --- |
 | PptxEditException | Thrown when an author with the supplied initials and the current name already exists in the collection. |


---


### setName {#setName}

| Name | Description |
| --- | --- |
| setName (String) | Gets or sets the author's name. Read/write String. |

 **Returns:**
void

 **Exception**

| Error | Condition |
| --- | --- |
 | PptxEditException | Thrown when an author with the supplied name and the current initials already exists in the collection. |


---


