---
title: MathParagraph()
second_title: Aspose.Slides for C++ API Reference
description: Initializes a new instance of the MathParagraph class.
type: docs
weight: 66
url: /aspose.slides.mathtext/mathparagraph/mathparagraph/
---
## MathParagraph::MathParagraph() constructor


Initializes a new instance of the [MathParagraph](../) class.

```cpp
Aspose::Slides::MathText::MathParagraph::MathParagraph()
```

## Remarks


Example: 
```cpp
auto mathParagraph = System::MakeObject<MathParagraph>();
```

## MathParagraph::MathParagraph(System::SharedPtr\<IMathBlock\>) constructor


Initializes a new instance of the [MathParagraph](../) class.

```cpp
Aspose::Slides::MathText::MathParagraph::MathParagraph(System::SharedPtr<IMathBlock> mathBlock)
```


### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| mathBlock | [System::SharedPtr](../../../system/sharedptr/)\<[IMathBlock](../../imathblock/)\> | The math block. |
## Remarks



Example: 
```cpp
auto mathParagraph = System::MakeObject<MathParagraph>(System::MakeObject<MathBlock>());
```

## See Also

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [MathParagraph](../)
* Class [IMathBlock](../../imathblock/)
* Namespace [Aspose::Slides::MathText](../../)
* Library [Aspose.Slides](../../../)