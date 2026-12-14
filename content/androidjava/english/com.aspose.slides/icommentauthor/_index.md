---
title: ICommentAuthor
second_title: Aspose.Slides for Android via Java API Reference
description: Represents an author of comments.
type: docs
url: /com.aspose.slides/icommentauthor/
---```
public interface ICommentAuthor
```

Represents an author of comments.
## Methods

| Method | Description |
| --- | --- |
| [getName()](#getName--) | Gets or sets the author's name. |
| [setName(String value)](#setName-java.lang.String-) | Gets or sets the author's name. |
| [getInitials()](#getInitials--) | Gets or sets the author's initials. |
| [setInitials(String value)](#setInitials-java.lang.String-) | Gets or sets the author's initials. |
| [getComments()](#getComments--) | Returns the collection of comments made by this author. |
| [remove()](#remove--) | Removes the author from the parent collection. |
### getName() {#getName--}
```
public abstract String getName()
```


Gets or sets the author's name. Read/write String.

**Returns:**
java.lang.String
### setName(String value) {#setName-java.lang.String-}
```
public abstract void setName(String value)
```


Gets or sets the author's name. Read/write String.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### getInitials() {#getInitials--}
```
public abstract String getInitials()
```


Gets or sets the author's initials. Read/write String.

**Returns:**
java.lang.String
### setInitials(String value) {#setInitials-java.lang.String-}
```
public abstract void setInitials(String value)
```


Gets or sets the author's initials. Read/write String.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| value | java.lang.String |  |

### getComments() {#getComments--}
```
public abstract ICommentCollection getComments()
```


Returns the collection of comments made by this author. Read-only [ICommentCollection](../../com.aspose.slides/icommentcollection).

**Returns:**
[ICommentCollection](../../com.aspose.slides/icommentcollection)
### remove() {#remove--}
```
public abstract void remove()
```


Removes the author from the parent collection.

