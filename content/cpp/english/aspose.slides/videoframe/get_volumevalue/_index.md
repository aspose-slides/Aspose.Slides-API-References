---
title: get_VolumeValue()
second_title: Aspose.Slides for C++ API Reference
description: "Returns the exact video volume as a percentage. The value is expressed as a percentage from 0 to 100. Use this property to read or set volume values that are more precise than the predefined levels available through the VideoFrame::Volume property. Read float."
type: docs
weight: 105
url: /aspose.slides/videoframe/get_volumevalue/
---
## VideoFrame::get_VolumeValue() method


Returns the exact video volume as a percentage. The value is expressed as a percentage from 0 to 100. Use this property to read or set volume values that are more precise than the predefined levels available through the [VideoFrame::Volume](../) property. Read **float**.

```cpp
float Aspose::Slides::VideoFrame::get_VolumeValue() override
```

## Remarks


Example: 
```cpp
auto pres = System::MakeObject<Presentation>(u"video.pptx");
auto videoFrame = System::ExplicitCast<IVideoFrame>(pres->get_Slide(0)->get_Shape(0));

// Read the current exact volume and set it to 75.5 percent.
float currentVolume = videoFrame->get_VolumeValue();
videoFrame->set_VolumeValue(75.5f);

pres->Save(u"video_with_volume.pptx", SaveFormat::Pptx);
```

## See Also

* Class [VideoFrame](../)
* Namespace [Aspose::Slides](../../)
* Library [Aspose.Slides](../../../)