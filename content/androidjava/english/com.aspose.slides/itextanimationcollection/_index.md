---
title: ITextAnimationCollection
second_title: Aspose.Slides for Android via Java API Reference
description: Represents collection of text animations.
type: docs
url: /com.aspose.slides/itextanimationcollection/
---
**All Implemented Interfaces:**
com.aspose.slides.IGenericCollection
```
public interface ITextAnimationCollection extends IGenericCollection<ITextAnimation>
```

Represents collection of text animations.
## Methods

| Method | Description |
| --- | --- |
| [get_Item(int index)](#get-Item-int-) | Returns element by index. |
| [get_Item(IShape shape)](#get-Item-com.aspose.slides.IShape-) | Returns all elements |
### get_Item(int index) {#get-Item-int-}
```
public abstract ITextAnimation get_Item(int index)
```


Returns element by index.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| index | int | The zero-based index. |

**Returns:**
[ITextAnimation](../../com.aspose.slides/itextanimation)
### get_Item(IShape shape) {#get-Item-com.aspose.slides.IShape-}
```
public abstract ITextAnimation[] get_Item(IShape shape)
```


Returns all elements

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| shape | [IShape](../../com.aspose.slides/ishape) | The shape. Value: The element at the specified index. |

**Returns:**
com.aspose.slides.ITextAnimation[]
