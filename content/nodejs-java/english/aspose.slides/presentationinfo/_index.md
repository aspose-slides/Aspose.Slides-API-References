---
title: PresentationInfo
second_title: Aspose.Sildes for Node.js via Java API Reference
description: 
type: docs

url: /aspose.slides/presentationinfo/
---

## PresentationInfo class

 Information about presentation file
 
### checkPassword {#checkPassword}

| Name | Description |
| --- | --- |
| checkPassword (String) | Checks whether a password is correct for a presentation protected with open password. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| password | String | The password to check. When the password is null or empty, this function returns false. |

 **Returns:**
boolean

 **Error**

| Error | Condition |
| --- | --- |
 | NotSupportedException | Thrown when the operation is not supported. |


---


### checkWriteProtection {#checkWriteProtection}

| Name | Description |
| --- | --- |
| checkWriteProtection (String) | Checks whether a password to modify is correct for a write protected presentation. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| password | String | The password to check. 1. You should check the #isWriteProtected property before calling this function. 2. When password is null or empty, this function returns false. |

 **Returns:**
boolean

 **Error**

| Error | Condition |
| --- | --- |
 | InvalidOperationException | Thrown when the operation is not valid in the current state. |


---


### getLoadFormat {#getLoadFormat}

| Name | Description |
| --- | --- |
| getLoadFormat () | Gets format of the binded presentation. Read-only LoadFormat. |

 **Returns:**
int


---


### isEncrypted {#isEncrypted}

| Name | Description |
| --- | --- |
| isEncrypted () | Gets True if binded presentation is encrypted, otherwise False. Read-only boolean. |

 **Returns:**
boolean


---


### isPasswordProtected {#isPasswordProtected}

| Name | Description |
| --- | --- |
| isPasswordProtected () | Gets a value that indicates whether a binded presentation is protected by a password to open. |

 **Returns:**
boolean


---


### isWriteProtected {#isWriteProtected}

| Name | Description |
| --- | --- |
| isWriteProtected () | Gets a value that indicates whether a binded presentation is write protected. If the presentation is protected by a password to open, the property value equals NotDefined. |

 **Returns:**
byte


---


### readDocumentProperties {#readDocumentProperties}

| Name | Description |
| --- | --- |
| readDocumentProperties () | Gets document properties of binded presentation. |

 **Returns:**
[DocumentProperties](../documentproperties)


---


### updateDocumentProperties {#updateDocumentProperties}

| Name | Description |
| --- | --- |
| updateDocumentProperties ([DocumentProperties](../documentproperties)) | Updates properties of binded presentation. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| documentProperties | [DocumentProperties](../documentproperties) | The document properties. |


---


### writeBindedPresentationToStream  {#writeBindedPresentationToStream }

| Name | Description |
| --- | --- |
| writeBindedPresentationToStream  (PresentationInfo, WriteStream) | Writes binded presentation to stream. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| presentationinfo | PresentationInfo  | link to self |
| stream | WriteStream | The stream must be seekable and writable. |


---


### writeBindedPresentation {#writeBindedPresentation}

| Name | Description |
| --- | --- |
| writeBindedPresentation (String) | Writes binded presentation to file. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| file | String | Presentation file. |


---


