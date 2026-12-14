---
title: LightRig
second_title: Aspose.Sildes for PHP via Java API Reference
description: 
type: docs

url: /aspose.slides/lightrig/
---

## LightRig class

 Represents LightRig.
 
### getDirection {#getDirection}

| Name | Description |
| --- | --- |
| getDirection () | Light direction. Read/write LightingDirection. |

 **Returns:**
int


---


### getLightType {#getLightType}

| Name | Description |
| --- | --- |
| getLightType () | Represents a preset light right that can be applied to a shape. The light rig represents a group of lights oriented in a specific way relative to a 3D scene. Read/write LightRigPresetType. |

 **Returns:**
int


---


### getRotation {#getRotation}

| Name | Description |
| --- | --- |
| getRotation () | A rotation is defined through the use of a latitude coordinate, a longitude coordinate, and a revolution about the axis as the latitude and longitude coordinates. first element in return array - latitude, second - longitude, third - revolution. Returns null if no rotation defined. |

 **Returns:**
float


---


### getVersion {#getVersion}

| Name | Description |
| --- | --- |
| getVersion () |  |

 **Returns:**
long


---


### setDirection {#setDirection}

| Name | Description |
| --- | --- |
| setDirection (int) | Light direction. Read/write LightingDirection. |

 **Returns:**
void


---


### setLightType {#setLightType}

| Name | Description |
| --- | --- |
| setLightType (int) | Represents a preset light right that can be applied to a shape. The light rig represents a group of lights oriented in a specific way relative to a 3D scene. Read/write LightRigPresetType. |

 **Returns:**
void


---


### setRotation {#setRotation}

| Name | Description |
| --- | --- |
| setRotation (float, float, float) | A rotation is defined through the use of a latitude coordinate, a longitude coordinate, and a revolution about the axis as the latitude and longitude coordinates. If any of coordinate value is Float.NaN, all rotation is undefined. |

 **Parameters:**

| Name | Type | Description |
| --- | --- | --- |
| latitude | float | The latitude. |
| longitude | float | The longitude. |
| revolution | float | The revolution. |

 **Returns:**
void


---


