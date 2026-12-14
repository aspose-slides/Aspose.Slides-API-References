---
title: MailMergeProcessor
second_title: Aspose.Slides for Android via Java API Reference
description: Performs a mail merge fills the placeholders of a template presentation with data and creates either a single presentation with the template slides repeated for every data set or a separate presentation for every data set.
type: docs
url: /com.aspose.slides/mailmergeprocessor/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.slides.IMailMergeProcessor](../../com.aspose.slides/imailmergeprocessor)
```
public final class MailMergeProcessor implements IMailMergeProcessor
```

Performs a mail merge: fills the placeholders of a template presentation with data and creates either a single presentation with the template slides repeated for every data set, or a separate presentation for every data set.

--------------------

**Placeholders.** A placeholder is a field name in double curly braces, for example \{\{title\}\}, placed in the text of the template. Placeholders are replaced on the slides, including grouped shapes and table cells, and in the speaker notes. Placeholders on layout and master slides are not replaced. Field names are case-insensitive. A placeholder whose field is not present in the data set is left unchanged. The inserted value takes the formatting of the first character of the placeholder. Values must not contain placeholder text: such a value may be replaced again with the value of another field.

**Template.** The template is not modified. It must contain at least one slide.

**Data.** The data is either built in code with [IMailMergeDataSource](../../com.aspose.slides/imailmergedatasource) or read from a CSV, XLSX, JSON or XML file or stream. The format is detected by the content, not by the file extension. Data that is not recognized as any of these formats causes NotSupportedException. Data that is recognized but does not follow the format described below causes InvalidDataException; its message contains the location of the error in the data. Every format must contain at least one data set.

**JSON.** The root object contains the sets array. Every set contains the fields array; every field contains the name and the value string. The optional version must be "1.0". The optional field type must be "text". Property names are case-sensitive; unknown properties are ignored. The data is read as UTF-8, or as UTF-16 when the data starts with a byte order mark.

```
{
   "version": "1.0",
   "sets": [
     {
       "fields": [
         { "name": "title", "value": "Laptop X1" },
         { "name": "price", "value": "$999" }
       ]
     },
     {
       "fields": [
         { "name": "title", "value": "Tablet S2" },
         { "name": "price", "value": "$499" }
       ]
     }
   ]
 }
```

**XML.** The root element template contains the sets element. Every set element contains field elements; every field contains the name and the value elements. An empty value element is an empty string. Element names are case-sensitive; unknown elements and comments are ignored. The encoding is taken from the XML declaration. Document type definitions (DTD) are not allowed.

```
<?xml version="1.0" encoding="utf-8"?>
 <template>
   <sets>
     <set>
       <field><name>title</name><value>Laptop X1</value></field>
       <field><name>price</name><value>$999</value></field>
     </set>
     <set>
       <field><name>title</name><value>Tablet S2</value></field>
       <field><name>price</name><value>$499</value></field>
     </set>
   </sets>
 </template>
```

**CSV.** Values are separated by a semicolon. The first row contains the field names and ends at the first empty name. Every following row is a data set; the data ends at the first empty row. Missing values at the end of a row are empty strings; values beyond the field names are ignored. A value that contains a semicolon, a quotation mark or a line break must be enclosed in quotation marks, and a quotation mark inside it is doubled. The data is read as UTF-8, or as UTF-16 when the data starts with a byte order mark.

```
title;price;description
 Laptop X1;$999;"14"" display; 16 GB RAM"
 Tablet S2;$499;
```

**XLSX.** The data is read from the first worksheet with the same rules as CSV: the first row contains the field names and ends at the first empty cell, every following row is a data set, and the data ends at the first empty row. An empty cell is an empty string. Numbers are converted to text with the invariant culture.
## Constructors

| Constructor | Description |
| --- | --- |
| [MailMergeProcessor()](#MailMergeProcessor--) | Initializes a new instance of the [MailMergeProcessor](../../com.aspose.slides/mailmergeprocessor) class. |
## Fields

| Field | Description |
| --- | --- |
| [TEMPLATE](#TEMPLATE) |  |
## Methods

| Method | Description |
| --- | --- |
| [mergeToSinglePresentation(IPresentation template, IMailMergeDataSource source)](#mergeToSinglePresentation-com.aspose.slides.IPresentation-com.aspose.slides.IMailMergeDataSource-) | Creates a single presentation in which the slides of the template are repeated for every data set of the data source and filled with its data. |
| [mergeToSinglePresentation(IPresentation template, InputStream data)](#mergeToSinglePresentation-com.aspose.slides.IPresentation-java.io.InputStream-) | Reads the data from a stream and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. |
| [mergeToSinglePresentation(IPresentation template, String dataPath)](#mergeToSinglePresentation-com.aspose.slides.IPresentation-java.lang.String-) | Reads the data from a file and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. |
| [mergeToMultiplePresentations(IPresentation template, IMailMergeDataSource source, MailMergedPresentationHandler handler)](#mergeToMultiplePresentations-com.aspose.slides.IPresentation-com.aspose.slides.IMailMergeDataSource-com.aspose.slides.MailMergedPresentationHandler-) | Creates a separate presentation for every data set of the data source, fills it with the data and passes it to the handler. |
| [mergeToMultiplePresentations(IPresentation template, InputStream data, MailMergedPresentationHandler handler)](#mergeToMultiplePresentations-com.aspose.slides.IPresentation-java.io.InputStream-com.aspose.slides.MailMergedPresentationHandler-) | Reads the data from a stream, creates a separate presentation for every data set, fills it with the data and passes it to the handler. |
| [mergeToMultiplePresentations(IPresentation template, String dataPath, MailMergedPresentationHandler handler)](#mergeToMultiplePresentations-com.aspose.slides.IPresentation-java.lang.String-com.aspose.slides.MailMergedPresentationHandler-) | Reads the data from a file, creates a separate presentation for every data set, fills it with the data and passes it to the handler. |
### MailMergeProcessor() {#MailMergeProcessor--}
```
public MailMergeProcessor()
```


Initializes a new instance of the [MailMergeProcessor](../../com.aspose.slides/mailmergeprocessor) class.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, "products.json");
>      try {
>          result.save("catalog.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  } finally {
>      template.dispose();
>  }
> ```

### TEMPLATE {#TEMPLATE}
```
public static final String TEMPLATE
```


### mergeToSinglePresentation(IPresentation template, IMailMergeDataSource source) {#mergeToSinglePresentation-com.aspose.slides.IPresentation-com.aspose.slides.IMailMergeDataSource-}
```
public final IPresentation mergeToSinglePresentation(IPresentation template, IMailMergeDataSource source)
```


Creates a single presentation in which the slides of the template are repeated for every data set of the data source and filled with its data.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  IMailMergeDataSet laptop = source.addDataSet();
>  laptop.addText("title", "Laptop X1");
>  laptop.addText("price", "$999");
>  IMailMergeDataSet tablet = source.addDataSet();
>  tablet.addText("title", "Tablet S2");
>  tablet.addText("price", "$499");
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, source);
>      try {
>          result.save("catalog.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| template | [IPresentation](../../com.aspose.slides/ipresentation) | The template presentation. It is not modified. |
| source | [IMailMergeDataSource](../../com.aspose.slides/imailmergedatasource) | The data to fill the template with. |

**Returns:**
[IPresentation](../../com.aspose.slides/ipresentation) - A new presentation that contains the template slides once for every data set, in the order of the data sets. The caller owns the presentation and must dispose it.
### mergeToSinglePresentation(IPresentation template, InputStream data) {#mergeToSinglePresentation-com.aspose.slides.IPresentation-java.io.InputStream-}
```
public final IPresentation mergeToSinglePresentation(IPresentation template, InputStream data)
```


Reads the data from a stream and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. The supported data formats are described in [IMailMergeProcessor](../../com.aspose.slides/imailmergeprocessor).

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  InputStream data = new FileInputStream("products.xml");
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, data);
>      try {
>          result.save("catalog.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| template | [IPresentation](../../com.aspose.slides/ipresentation) | The template presentation. It is not modified. |
| data | java.io.InputStream | The stream with CSV, XLSX, JSON or XML data. The data is read from the current position. Streams that do not support seeking are supported. The stream is not closed. |

**Returns:**
[IPresentation](../../com.aspose.slides/ipresentation) - A new presentation that contains the template slides once for every data set, in the order of the data sets. The caller owns the presentation and must dispose it.
### mergeToSinglePresentation(IPresentation template, String dataPath) {#mergeToSinglePresentation-com.aspose.slides.IPresentation-java.lang.String-}
```
public final IPresentation mergeToSinglePresentation(IPresentation template, String dataPath)
```


Reads the data from a file and creates a single presentation in which the slides of the template are repeated for every data set and filled with its data. The supported data formats are described in [IMailMergeProcessor](../../com.aspose.slides/imailmergeprocessor).

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      IPresentation result = mailMerge.mergeToSinglePresentation(template, "products.json");
>      try {
>          result.save("catalog.pptx", SaveFormat.Pptx);
>      } finally {
>          result.dispose();
>      }
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| template | [IPresentation](../../com.aspose.slides/ipresentation) | The template presentation. It is not modified. |
| dataPath | java.lang.String | The path to a CSV, XLSX, JSON or XML file. The format is detected by the file content, not by the extension. |

**Returns:**
[IPresentation](../../com.aspose.slides/ipresentation) - A new presentation that contains the template slides once for every data set, in the order of the data sets. The caller owns the presentation and must dispose it.
### mergeToMultiplePresentations(IPresentation template, IMailMergeDataSource source, MailMergedPresentationHandler handler) {#mergeToMultiplePresentations-com.aspose.slides.IPresentation-com.aspose.slides.IMailMergeDataSource-com.aspose.slides.MailMergedPresentationHandler-}
```
public final void mergeToMultiplePresentations(IPresentation template, IMailMergeDataSource source, MailMergedPresentationHandler handler)
```


Creates a separate presentation for every data set of the data source, fills it with the data and passes it to the handler. See [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler) for the rules the handler must follow.

--------------------

> ```
> MailMergeDataSource source = new MailMergeDataSource();
>  source.addDataSet().addText("title", "Laptop X1");
>  source.addDataSet().addText("title", "Tablet S2");
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, source, (presentation, args) ->
>      {
>          presentation.save(args.getDataSet().getText("title") + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| template | [IPresentation](../../com.aspose.slides/ipresentation) | The template presentation. It is not modified. |
| source | [IMailMergeDataSource](../../com.aspose.slides/imailmergedatasource) | The data to fill the template with. |
| handler | [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler) | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### mergeToMultiplePresentations(IPresentation template, InputStream data, MailMergedPresentationHandler handler) {#mergeToMultiplePresentations-com.aspose.slides.IPresentation-java.io.InputStream-com.aspose.slides.MailMergedPresentationHandler-}
```
public final void mergeToMultiplePresentations(IPresentation template, InputStream data, MailMergedPresentationHandler handler)
```


Reads the data from a stream, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [IMailMergeProcessor](../../com.aspose.slides/imailmergeprocessor). See [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler) for the rules the handler must follow.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  InputStream data = new FileInputStream("products.xlsx");
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, data, (presentation, args) ->
>      {
>          presentation.save("product_" + (args.getIndex() + 1) + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| template | [IPresentation](../../com.aspose.slides/ipresentation) | The template presentation. It is not modified. |
| data | java.io.InputStream | The stream with CSV, XLSX, JSON or XML data. The data is read from the current position. Streams that do not support seeking are supported. The stream is not closed. |
| handler | [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler) | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

### mergeToMultiplePresentations(IPresentation template, String dataPath, MailMergedPresentationHandler handler) {#mergeToMultiplePresentations-com.aspose.slides.IPresentation-java.lang.String-com.aspose.slides.MailMergedPresentationHandler-}
```
public final void mergeToMultiplePresentations(IPresentation template, String dataPath, MailMergedPresentationHandler handler)
```


Reads the data from a file, creates a separate presentation for every data set, fills it with the data and passes it to the handler. The supported data formats are described in [IMailMergeProcessor](../../com.aspose.slides/imailmergeprocessor). See [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler) for the rules the handler must follow.

--------------------

> ```
> MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, "products.csv", (presentation, args) ->
>      {
>          presentation.save("product_" + (args.getIndex() + 1) + ".pptx", SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| template | [IPresentation](../../com.aspose.slides/ipresentation) | The template presentation. It is not modified. |
| dataPath | java.lang.String | The path to a CSV, XLSX, JSON or XML file. The format is detected by the file content, not by the extension. |
| handler | [MailMergedPresentationHandler](../../com.aspose.slides/mailmergedpresentationhandler) | The method that receives every created presentation, for example to save it. The presentation is disposed after the handler returns. |

