---
title: NewLineType
second_title: Aspose.Slides for Android via Java API Reference
description: Type of new line that will be used in generated document.
type: docs
url: /com.aspose.slides/newlinetype/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class NewLineType extends System.Enum
```

Type of new line that will be used in generated document.

--------------------

> ```
> Example
>  
>  Presentation pres = new Presentation(presentationFileName);
>  try {
>      FileOutputStream stream = new FileOutputStream("MdFileForGitHubFlavor");
>      try {
>          MarkdownSaveOptions markdownSaveOptions = new MarkdownSaveOptions();
>          markdownSaveOptions.setShowHiddenSlides(true);
>          markdownSaveOptions.setShowSlideNumber(true);
>          markdownSaveOptions.setFlavor(Flavor.Github);
>          markdownSaveOptions.setExportType(MarkdownExportType.Sequential);
>          markdownSaveOptions.setNewLineType(NewLineType.Windows);
>          markdownSaveOptions.setBasePath(documentResourcesPath);
> 
>          pres.save(stream, new int[]{1, 2, 3, 4, 5, 6, 7, 8, 9}, SaveFormat.Md, markdownSaveOptions);
>      } finally {
>          if (stream != null) stream.close();
>      }
>  } catch (Exception e) {
>  } finally {
>      if (pres != null) pres.dispose();
>  }
> ```
## Fields

| Field | Description |
| --- | --- |
| [Windows](#Windows) | Windows new line sequence: carriage return followed by line feed (\\r\\n). |
| [Unix](#Unix) | Unix and macOS new line sequence: line feed (\\n). |
| [Mac](#Mac) | Classic Mac OS (OS 9) new line sequence: carriage return (\\r). |
### Windows {#Windows}
```
public static final int Windows
```


Windows new line sequence: carriage return followed by line feed (\\r\\n).

### Unix {#Unix}
```
public static final int Unix
```


Unix and macOS new line sequence: line feed (\\n).

### Mac {#Mac}
```
public static final int Mac
```


Classic Mac OS (OS 9) new line sequence: carriage return (\\r).

