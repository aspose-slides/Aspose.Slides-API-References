---
title: MailMergedPresentationHandler
second_title: Aspose.Slides for Android via Java API Reference
description: 
type: docs
url: /com.aspose.slides/mailmergedpresentationhandler/
---```
public interface MailMergedPresentationHandler
```
## Methods

| Method | Description |
| --- | --- |
| [invoke(IPresentation presentation, IMailMergedPresentationArgs args)](#invoke-com.aspose.slides.IPresentation-com.aspose.slides.IMailMergedPresentationArgs-) | Represents the method that receives each presentation created by [IMailMergeProcessor.mergeToMultiplePresentations(IPresentation,IMailMergeDataSource,MailMergedPresentationHandler)](../../com.aspose.slides/imailmergeprocessor\#mergeToMultiplePresentations-IPresentation-IMailMergeDataSource-MailMergedPresentationHandler-). |
### invoke(IPresentation presentation, IMailMergedPresentationArgs args) {#invoke-com.aspose.slides.IPresentation-com.aspose.slides.IMailMergedPresentationArgs-}
```
public abstract void invoke(IPresentation presentation, IMailMergedPresentationArgs args)
```


Represents the method that receives each presentation created by [IMailMergeProcessor.mergeToMultiplePresentations(IPresentation,IMailMergeDataSource,MailMergedPresentationHandler)](../../com.aspose.slides/imailmergeprocessor\#mergeToMultiplePresentations-IPresentation-IMailMergeDataSource-MailMergedPresentationHandler-). The handler is called once for every data set, after the presentation is filled with its data.

--------------------

The presentation is owned by the mail merge and is disposed as soon as the handler returns. Save it or copy the required data inside the handler. Do not keep a reference to the presentation after the handler returns and do not dispose it.

The handler is called on the calling thread, one presentation at a time, in the order of the data sets in the data source. Only one created presentation is kept in memory at a time.

An exception thrown by the handler stops the mail merge and is passed to the caller unchanged. The presentations already passed to the handler are not affected; the remaining data sets are not processed.

--------------------

> ```
> String outputFolder = "output";
>  Files.createDirectories(Paths.get(outputFolder));
>  MailMergeProcessor mailMerge = new MailMergeProcessor();
>  Presentation template = new Presentation("template.pptx");
>  try {
>      mailMerge.mergeToMultiplePresentations(template, "products.json", (presentation, args) ->
>      {
>          String path = outputFolder +  "/product_" + (args.getIndex() + 1) + ".pptx";
>          presentation.save(path, SaveFormat.Pptx);
>      });
>  } finally {
>      template.dispose();
>  }
> ```

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| presentation | [IPresentation](../../com.aspose.slides/ipresentation) | The presentation created from the template and filled with the data of the current data set. |
| args | [IMailMergedPresentationArgs](../../com.aspose.slides/imailmergedpresentationargs) | Information about the presentation: the index and the data set it was created from. |

