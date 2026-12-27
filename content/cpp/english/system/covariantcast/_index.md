---
title: CovariantCast()
second_title: Aspose.Slides for C++ API Reference
description: Performs covariant cast from some object to covariant interface which it implements.
type: docs
weight: 3095
url: /system/covariantcast/
---
## System::CovariantCast(const From&) function


Performs covariant cast from some object to covariant interface which it implements.

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


### Template parameters

| Parameter | Description |
| --- | --- |
| From | Type of the interface to cast from. |
| To | Type of the interface to cast to. |

### Arguments

| Parameter | Type | Description |
| --- | --- | --- |
| from | const From& | [Object](../object/) that implements interface of type From to cast from. |

### Return Value

Proxy adapter that implements To interface and stores from object inside

## See Also

* Namespace [System](../)
* Library [Aspose.Slides](../../)