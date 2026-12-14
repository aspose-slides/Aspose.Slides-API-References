---
title: EffectFormat
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/effectformat/
---

## EffectFormat class

 Represents effect properties of shape.
 
### disableBlurEffect {#disableBlurEffect}

| Name | Description |
| --- | --- |
| disableBlurEffect () | Disables blur effect. |

 **Returns:**
void


---


### disableFillOverlayEffect {#disableFillOverlayEffect}

| Name | Description |
| --- | --- |
| disableFillOverlayEffect () | Disables fill overlay effect. |

 **Returns:**
void


---


### disableGlowEffect {#disableGlowEffect}

| Name | Description |
| --- | --- |
| disableGlowEffect () | Disable glow effect. |

 **Returns:**
void


---


### disableInnerShadowEffect {#disableInnerShadowEffect}

| Name | Description |
| --- | --- |
| disableInnerShadowEffect () | Disables inner shadow effect. |

 **Returns:**
void


---


### disableOuterShadowEffect {#disableOuterShadowEffect}

| Name | Description |
| --- | --- |
| disableOuterShadowEffect () | Disables outer shadow effect. |

 **Returns:**
void


---


### disablePresetShadowEffect {#disablePresetShadowEffect}

| Name | Description |
| --- | --- |
| disablePresetShadowEffect () | Disables preset shadow effect. |

 **Returns:**
void


---


### disableReflectionEffect {#disableReflectionEffect}

| Name | Description |
| --- | --- |
| disableReflectionEffect () | Disables reflection effect. |

 **Returns:**
void


---


### disableSoftEdgeEffect {#disableSoftEdgeEffect}

| Name | Description |
| --- | --- |
| disableSoftEdgeEffect () | Disables soft edge effect. |

 **Returns:**
void


---


### enableFillOverlayEffect {#enableFillOverlayEffect}

| Name | Description |
| --- | --- |
| enableFillOverlayEffect () | Enables fill overlay effect. |

 **Returns:**
void


---


### enableGlowEffect {#enableGlowEffect}

| Name | Description |
| --- | --- |
| enableGlowEffect () | Enables glow effect. |

 **Returns:**
void


---


### enableInnerShadowEffect {#enableInnerShadowEffect}

| Name | Description |
| --- | --- |
| enableInnerShadowEffect () | Enables inner shadow effect. |

 **Returns:**
void


---


### enableOuterShadowEffect {#enableOuterShadowEffect}

| Name | Description |
| --- | --- |
| enableOuterShadowEffect () | Enables outer shadow effect. |

 **Returns:**
void


---


### enablePresetShadowEffect {#enablePresetShadowEffect}

| Name | Description |
| --- | --- |
| enablePresetShadowEffect () | Enables preset shadows effect. |

 **Returns:**
void


---


### enableReflectionEffect {#enableReflectionEffect}

| Name | Description |
| --- | --- |
| enableReflectionEffect () | Enables reflection effect. |

 **Returns:**
void


---


### enableSoftEdgeEffect {#enableSoftEdgeEffect}

| Name | Description |
| --- | --- |
| enableSoftEdgeEffect () | Enables soft edge effect. |

 **Returns:**
void


---


### getBlurEffect {#getBlurEffect}

| Name | Description |
| --- | --- |
| getBlurEffect () | Blur effect. Read/write IBlur. |

 **Returns:**
[Blur](../blur)


---


### getEffective {#getEffective}

| Name | Description |
| --- | --- |
| getEffective () | Gets effective effect formatting data with the inheritance applied. |

 **Returns:**
EffectFormatEffectiveData


---


### getFillOverlayEffect {#getFillOverlayEffect}

| Name | Description |
| --- | --- |
| getFillOverlayEffect () | Fill overlay effect. Read/write IFillOverlay. |

 **Returns:**
[FillOverlay](../filloverlay)


---


### getGlowEffect {#getGlowEffect}

| Name | Description |
| --- | --- |
| getGlowEffect () | Glow effect. Read/write IGlow. |

 **Returns:**
[Glow](../glow)


---


### getInnerShadowEffect {#getInnerShadowEffect}

| Name | Description |
| --- | --- |
| getInnerShadowEffect () | Inner shadow. Read/write IInnerShadow. |

 **Returns:**
[InnerShadow](../innershadow)


---


### getOuterShadowEffect {#getOuterShadowEffect}

| Name | Description |
| --- | --- |
| getOuterShadowEffect () | Outer shadow. Read/write IOuterShadow. |

 **Returns:**
[OuterShadow](../outershadow)


---


### getPresetShadowEffect {#getPresetShadowEffect}

| Name | Description |
| --- | --- |
| getPresetShadowEffect () | Preset shadow. Read/write IPresetShadow. |

 **Returns:**
[PresetShadow](../presetshadow)


---


### getReflectionEffect {#getReflectionEffect}

| Name | Description |
| --- | --- |
| getReflectionEffect () | Reflection. Read/write IReflection. |

 **Returns:**
[Reflection](../reflection)


---


### getSoftEdgeEffect {#getSoftEdgeEffect}

| Name | Description |
| --- | --- |
| getSoftEdgeEffect () | Soft edge. Read/write ISoftEdge. |

 **Returns:**
[SoftEdge](../softedge)


---


### getVersion {#getVersion}

| Name | Description |
| --- | --- |
| getVersion () |  |

 **Returns:**
long


---


### isNoEffects {#isNoEffects}

| Name | Description |
| --- | --- |
| isNoEffects () | Returns true if all effects are disabled (as just created, default EffectFormat object). Read-only boolean. |

 **Returns:**
boolean


---


### setBlurEffect {#setBlurEffect}

| Name | Description |
| --- | --- |
| setBlurEffect ([Blur](../blur)) | Blur effect. Read/write IBlur. |

 **Returns:**
void


---


### setBlurEffect {#setBlurEffect}

| Name | Description |
| --- | --- |
| setBlurEffect (double, boolean) | Sets the blur effect. The radius must be finite and non-negative. The maximum radius is approximately 169,093.2 points (2,147,483,647 EMUs). |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| radius | double | The blur radius, in points. |
| grow | boolean | {@code true} to allow the blur to extend beyond the object's original bounds, or {@code false} to keep it within those bounds. |

 **Returns:**
void

 **Exception**

| Error | Condition |
| --- | --- |
 | ArgumentOutOfRangeException | {@code radius} is negative, NaN, or infinite, or its value exceeds Integer#MAX_VALUE after conversion to EMUs. |


---


### setFillOverlayEffect {#setFillOverlayEffect}

| Name | Description |
| --- | --- |
| setFillOverlayEffect ([FillOverlay](../filloverlay)) | Fill overlay effect. Read/write IFillOverlay. |

 **Returns:**
void


---


### setGlowEffect {#setGlowEffect}

| Name | Description |
| --- | --- |
| setGlowEffect ([Glow](../glow)) | Glow effect. Read/write IGlow. |

 **Returns:**
void


---


### setInnerShadowEffect {#setInnerShadowEffect}

| Name | Description |
| --- | --- |
| setInnerShadowEffect ([InnerShadow](../innershadow)) | Inner shadow. Read/write IInnerShadow. |

 **Returns:**
void


---


### setOuterShadowEffect {#setOuterShadowEffect}

| Name | Description |
| --- | --- |
| setOuterShadowEffect ([OuterShadow](../outershadow)) | Outer shadow. Read/write IOuterShadow. |

 **Returns:**
void


---


### setPresetShadowEffect {#setPresetShadowEffect}

| Name | Description |
| --- | --- |
| setPresetShadowEffect ([PresetShadow](../presetshadow)) | Preset shadow. Read/write IPresetShadow. |

 **Returns:**
void


---


### setReflectionEffect {#setReflectionEffect}

| Name | Description |
| --- | --- |
| setReflectionEffect ([Reflection](../reflection)) | Reflection. Read/write IReflection. |

 **Returns:**
void


---


### setSoftEdgeEffect {#setSoftEdgeEffect}

| Name | Description |
| --- | --- |
| setSoftEdgeEffect ([SoftEdge](../softedge)) | Soft edge. Read/write ISoftEdge. |

 **Returns:**
void


---


