---
title: Presentation class
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/presentation/
---


## Presentation class

Represents a Microsoft PowerPoint presentation.

The Presentation type exposes the following members:

## Constructors

| Constructor | Description |
| :- | :- |
| [`__init__(self)`](/slides/python-net/aspose.slides/presentation/__init__/#) | This constructor creates new presentation from scratch.<br/>            Created presentation has one empty slide. |
| [`__init__(self, load_options)`](/slides/python-net/aspose.slides/presentation/__init__/#loadoptions) | This constructor creates new presentation from scratch.<br/>            Created presentation has one empty slide. |
| [`__init__(self, stream)`](/slides/python-net/aspose.slides/presentation/__init__/#iorawiobase) | This constructor is the primary mechanism for reading an existing Presentation. |
| [`__init__(self, stream, load_options)`](/slides/python-net/aspose.slides/presentation/__init__/#iorawiobase-loadoptions) | This constructor is the primary mechanism for reading an existing Presentation. |
| [`__init__(self, file)`](/slides/python-net/aspose.slides/presentation/__init__/#str) | This constructor gets a source file path from which<br/>             the contents of the Presentation are read. |
| [`__init__(self, file, load_options)`](/slides/python-net/aspose.slides/presentation/__init__/#str-loadoptions) | This constructor gets a source file path from which<br/>            the contents of the Presentation are read. |

## Properties

| Property | Description |
| :- | :- |
| [`current_date_time`](/slides/python-net/aspose.slides/presentation/current_date_time/) | Returns or sets date and time which will substitute content of datetime fields.<br/>            Time of this Presentation object creation by default.<br/>            Read/write **System.DateTime**. |
| [`header_footer_manager`](/slides/python-net/aspose.slides/presentation/header_footer_manager/) | Returns actual HeaderFooter manager.<br/>            Read-only [`IPresentationHeaderFooterManager`](/slides/python-net/aspose.slides/ipresentationheaderfootermanager). |
| [`protection_manager`](/slides/python-net/aspose.slides/presentation/protection_manager/) | Gets manager of the permissions for this presentation.<br/>            Read-only [`IProtectionManager`](/slides/python-net/aspose.slides/iprotectionmanager). |
| [`slides`](/slides/python-net/aspose.slides/presentation/slides/) | Returns a list of all slides that are defined in the presentation.<br/>            Read-only [`ISlideCollection`](/slides/python-net/aspose.slides/islidecollection). |
| [`sections`](/slides/python-net/aspose.slides/presentation/sections/) | Returns a list of all slides sections that are defined in the presentation.<br/>            Read-only [`ISectionCollection`](/slides/python-net/aspose.slides/isectioncollection). |
| [`slide_size`](/slides/python-net/aspose.slides/presentation/slide_size/) | Returns slide size object.<br/>            Read-only [`ISlideSize`](/slides/python-net/aspose.slides/islidesize). |
| [`notes_size`](/slides/python-net/aspose.slides/presentation/notes_size/) | Returns notes slide size object.<br/>            Read-only [`INotesSize`](/slides/python-net/aspose.slides/inotessize). |
| [`layout_slides`](/slides/python-net/aspose.slides/presentation/layout_slides/) | Returns a list of all layout slides that are defined in the presentation.<br/>            Read-only [`IGlobalLayoutSlideCollection`](/slides/python-net/aspose.slides/igloballayoutslidecollection). |
| [`masters`](/slides/python-net/aspose.slides/presentation/masters/) | Returns a list of all master slides that are defined in the presentation.<br/>            Read-only [`IMasterSlideCollection`](/slides/python-net/aspose.slides/imasterslidecollection). |
| [`master_notes_slide_manager`](/slides/python-net/aspose.slides/presentation/master_notes_slide_manager/) | Returns notes master manager.<br/>            Read-only [`IMasterNotesSlideManager`](/slides/python-net/aspose.slides/imasternotesslidemanager). |
| [`master_handout_slide_manager`](/slides/python-net/aspose.slides/presentation/master_handout_slide_manager/) | Returns handout master manager.<br/>            Read-only [`IMasterHandoutSlideManager`](/slides/python-net/aspose.slides/imasterhandoutslidemanager). |
| [`fonts_manager`](/slides/python-net/aspose.slides/presentation/fonts_manager/) | Returns fonts manager.<br/>            Read-only [`IFontsManager`](/slides/python-net/aspose.slides/ifontsmanager). |
| [`default_text_style`](/slides/python-net/aspose.slides/presentation/default_text_style/) | Returns default text style for shapes.<br/>            Read-only [`ITextStyle`](/slides/python-net/aspose.slides/itextstyle). |
| [`comment_authors`](/slides/python-net/aspose.slides/presentation/comment_authors/) | Returns the collection of comments autors.<br/>            Read-only [`ICommentAuthorCollection`](/slides/python-net/aspose.slides/icommentauthorcollection). |
| [`document_properties`](/slides/python-net/aspose.slides/presentation/document_properties/) | Returns DocumentProperties object which contains standard and custom document properties.<br/>            Read-only [`IDocumentProperties`](/slides/python-net/aspose.slides/idocumentproperties). |
| [`images`](/slides/python-net/aspose.slides/presentation/images/) | Returns the collection of all images in the presentation.<br/>            Read-only [`IImageCollection`](/slides/python-net/aspose.slides/iimagecollection). |
| [`audios`](/slides/python-net/aspose.slides/presentation/audios/) | Returns the collection of all embedded audio files in the presentation.<br/>            Read-only [`IAudioCollection`](/slides/python-net/aspose.slides/iaudiocollection). |
| [`videos`](/slides/python-net/aspose.slides/presentation/videos/) | Returns the collection of all embedded video files in the presentation.<br/>            Read-only [`IVideoCollection`](/slides/python-net/aspose.slides/ivideocollection). |
| [`slide_show_settings`](/slides/python-net/aspose.slides/presentation/slide_show_settings/) | Returns the slide show settings for the presentation. |
| [`digital_signatures`](/slides/python-net/aspose.slides/presentation/digital_signatures/) | Returns the collection of signatures used to sign the presentation.<br/>            Read-only [`IDigitalSignatureCollection`](/slides/python-net/aspose.slides/idigitalsignaturecollection). |
| [`custom_data`](/slides/python-net/aspose.slides/presentation/custom_data/) | Returns the presentation's custom data.<br/>            Read-only [`ICustomData`](/slides/python-net/aspose.slides/icustomdata). |
| [`all_custom_xml_parts`](/slides/python-net/aspose.slides/presentation/all_custom_xml_parts/) | Returns all custom data parts in the presentaion.<br/>            Read-only [`ICustomXmlPart`](/slides/python-net/aspose.slides/icustomxmlpart)[]. |
| [`vba_project`](/slides/python-net/aspose.slides/presentation/vba_project/) | Gets or sets VBA project with presentation macros.<br/>            Read/write [`IVbaProject`](/slides/python-net/aspose.slides.vba/ivbaproject). |
| [`hyperlink_queries`](/slides/python-net/aspose.slides/presentation/hyperlink_queries/) | Provides easy access to all hyperlinks contained in all presentation slides (not in master, layout, notes slides).<br/>            Read-only [`IHyperlinkQueries`](/slides/python-net/aspose.slides/ihyperlinkqueries). |
| [`view_properties`](/slides/python-net/aspose.slides/presentation/view_properties/) | Gets presentation wide view properties.<br/>            Read-only [`IViewProperties`](/slides/python-net/aspose.slides/iviewproperties). |
| [`first_slide_number`](/slides/python-net/aspose.slides/presentation/first_slide_number/) | Represents the first slide number in the presentation |
| [`sensitivity_labels`](/slides/python-net/aspose.slides/presentation/sensitivity_labels/) | Returns the collection of sensitivity labels applied to the presentation document.<br/>            Read-only [`ISensitivityLabelCollection`](/slides/python-net/aspose.slides/isensitivitylabelcollection). |
| [`source_format`](/slides/python-net/aspose.slides/presentation/source_format/) | Returns information about from which format presentation was loaded.<br/>            Read-only [`SourceFormat`](/slides/python-net/aspose.slides/sourceformat). |
| [`master_theme`](/slides/python-net/aspose.slides/presentation/master_theme/) | Returns master theme.<br/>            Read-only [`IMasterTheme`](/slides/python-net/aspose.slides.theme/imastertheme). |
| [`presentation`](/slides/python-net/aspose.slides/presentation/presentation/) |  |

## Methods

| Method | Description |
| :- | :- |
| [`save(self, fname, format)`](/slides/python-net/aspose.slides/presentation/save/#str-asposeslidesexportsaveformat) | Saves all slides of a presentation to a file with the specified format. |
| [`save(self, stream, format)`](/slides/python-net/aspose.slides/presentation/save/#iorawiobase-asposeslidesexportsaveformat) | Saves all slides of a presentation to a stream in the specified format. |
| [`save(self, fname, format, options)`](/slides/python-net/aspose.slides/presentation/save/#str-asposeslidesexportsaveformat-asposeslidesexportisaveoptions) | Saves all slides of a presentation to a file with the specified format and with additional options. |
| [`save(self, stream, format, options)`](/slides/python-net/aspose.slides/presentation/save/#iorawiobase-asposeslidesexportsaveformat-asposeslidesexportisaveoptions) | Saves all slides of a presentation to a stream in the specified format and with additional options. |
| [`save(self, options)`](/slides/python-net/aspose.slides/presentation/save/#asposeslidesexportxamlixamloptions) | Saves all slides of a presentation to a set of files representing XAML markup. |
| [`save(self, fname, slides, format)`](/slides/python-net/aspose.slides/presentation/save/#str-listint-asposeslidesexportsaveformat) | Saves specified slides of a presentation to a file with the specified format with page number keeping. |
| [`save(self, fname, slides, format, options)`](/slides/python-net/aspose.slides/presentation/save/#str-listint-asposeslidesexportsaveformat-asposeslidesexportisaveoptions) | Saves specified slides of a presentation to a file with the specified format with page number keeping. |
| [`save(self, stream, slides, format)`](/slides/python-net/aspose.slides/presentation/save/#iorawiobase-listint-asposeslidesexportsaveformat) | Saves specified slides of a presentation to a stream in the specified format with page number keeping. |
| [`save(self, stream, slides, format, options)`](/slides/python-net/aspose.slides/presentation/save/#iorawiobase-listint-asposeslidesexportsaveformat-asposeslidesexportisaveoptions) | Saves specified slides of a presentation to a stream in the specified format with page number keeping. |
| [`get_images(self, options)`](/slides/python-net/aspose.slides/presentation/get_images/#asposeslidesexportirenderingoptions) | Returns a Image objects for all slides of a presentation. |
| [`get_images(self, options, slides)`](/slides/python-net/aspose.slides/presentation/get_images/#asposeslidesexportirenderingoptions-listint) | Returns a Thumbnail Image objects for specified slides of a presentation. |
| [`get_images(self, options, scale_x, scale_y)`](/slides/python-net/aspose.slides/presentation/get_images/#asposeslidesexportirenderingoptions-float-float) | Returns a Thumbnail Image objects for all slides of a presentation with custom scaling. |
| [`get_images(self, options, slides, scale_x, scale_y)`](/slides/python-net/aspose.slides/presentation/get_images/#asposeslidesexportirenderingoptions-listint-float-float) | Returns a Thumbnail Image objects for specified slides of a presentation with custom scaling. |
| [`get_images(self, options, image_size)`](/slides/python-net/aspose.slides/presentation/get_images/#asposeslidesexportirenderingoptions-asposeslidessize) | Returns a Thumbnail Image objects for all slides of a presentation with specified size. |
| [`get_images(self, options, slides, image_size)`](/slides/python-net/aspose.slides/presentation/get_images/#asposeslidesexportirenderingoptions-listint-asposeslidessize) | Returns a Thumbnail Image objects for specified slides of a presentation with specified size. |
| [`highlight_text(self, text, highlight_color)`](/slides/python-net/aspose.slides/presentation/highlight_text/#str-asposeslidescolor) | Highlights all matches of the sample text with the specified color. |
| [`highlight_text(self, text, highlight_color, options, callback)`](/slides/python-net/aspose.slides/presentation/highlight_text/#str-asposeslidescolor-itextsearchoptions-ifindresultcallback) | Highlights all matches of the sample text with the specified color. |
| [`get_slide_by_id(self, id)`](/slides/python-net/aspose.slides/presentation/get_slide_by_id/#int) | Returns a Slide, MasterSlide or LayoutSlide by Id. |
| [`join_portions_with_same_formatting(self)`](/slides/python-net/aspose.slides/presentation/join_portions_with_same_formatting/#) | Joins runs with same formatting in all paragraphs in all acceptable shapes in all slides. |
| [`highlight_regex(self, regex, highlight_color)`](/slides/python-net/aspose.slides/presentation/highlight_regex/#str-asposeslidescolor) | Highlights all matches of the regular expression with the specified color. |
| [`replace_text(self, old_text, new_text, options, callback)`](/slides/python-net/aspose.slides/presentation/replace_text/#str-str-itextsearchoptions-ifindresultcallback) | Replaces all occurrences of the specified text with another specified text. |
| [`replace_regex(self, regex, new_text)`](/slides/python-net/aspose.slides/presentation/replace_regex/#str-str) | Replaces all matches of the regular expression with the specified string. |
| [`refresh_charts_data(self, skip_failed_charts)`](/slides/python-net/aspose.slides/presentation/refresh_charts_data/#bool) | Reloads the data for all charts in the presentation from their source workbooks. |


### See Also
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

