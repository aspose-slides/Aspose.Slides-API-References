---
title: max_blobs_bytes_in_memory property
second_title: Aspose.Slides for Python via .NET API Reference
description: 
type: docs
url: /aspose.slides/iblobmanagementoptions/max_blobs_bytes_in_memory/
weight: 20
---


## max_blobs_bytes_in_memory property
Defines the maximum total size (in bytes) that all BLOBs may occupy in memory. By default, all BLOBs
            are loaded into memory; only once this limit is reached are alternative mechanisms (such as temporary
            files) employed. Keeping BLOBs in memory maximizes performance but can lead to high memory usage. Use
            this property to tailor behavior to your environment or requirements.


### Remarks

This property is ignored if [`IBlobManagementOptions.is_temporary_files_allowed`](/slides/python-net/aspose.slides/iblobmanagementoptions/is_temporary_files_allowed) is set to false, since memory is then
            the only storage location available and limiting in-memory BLOB usage has no effect.
            
The default value is 629,145,600 bytes (600 MB).


You may set this property to zero, but a small minimum amount of memory will still be reserved.

### Definition:
```python
@property
def max_blobs_bytes_in_memory(self):
    ...

@max_blobs_bytes_in_memory.setter
def max_blobs_bytes_in_memory(self, value):
    ...
```


### See Also
* class [`IBlobManagementOptions`](/slides/python-net/aspose.slides/iblobmanagementoptions)
* module [`aspose.slides`](/slides/python-net/aspose.slides)
* library [`Aspose.Slides`](/slides/python-net)

