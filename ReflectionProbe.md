### Description
Component that captures the surrounding environment into a cubemap texture.

- C++ related class: [`OvCore::ECS::Components::CReflectionProbe`](https://github.com/Overload-Technologies/Overload/blob/main/Sources/Overload/OvCore/include/OvCore/ECS/Components/CReflectionProbe.h)
- Inherits from lua usertype: [`Component`](Component)

### Variables
_This usertype has no variables_

### Constructors
_This usertype has no constructors_

### Functions
|Name|Input|Output|Description|
|-|-|-|-|
|SetRefreshMode|`ReflectionProbe`: instance<br>`ReflectionProbeRefreshMode`: mode||Sets the refresh mode of the reflection probe|
|GetRefreshMode|`ReflectionProbe`: instance|`ReflectionProbeRefreshMode`|Returns the refresh mode of the reflection probe|
|SetCaptureSpeed|`ReflectionProbe`: instance<br>`ReflectionProbeCaptureSpeed`: speed||Determines how many faces the reflection probe should capture per frame|
|GetCaptureSpeed|`ReflectionProbe`: instance|`ReflectionProbeCaptureSpeed`|Returns the capture speed (number of faces captured per frame)|
|SetInfluencePolicy|`ReflectionProbe`: instance<br>`ReflectionProbeInfluencePolicy`: policy||Determines the influence policy of the reflection probe|
|GetInfluencePolicy|`ReflectionProbe`: instance|`ReflectionProbeInfluencePolicy`|Returns the influence policy of the reflection probe|
|SetInfluenceSize|`ReflectionProbe`: instance<br>`FVector3`: size||Sets the size of the influence volume of the reflection probe|
|GetInfluenceSize|`ReflectionProbe`: instance|`FVector3`|Returns the size of the reflection probe volume|
|SetInfluenceOffset|`ReflectionProbe`: instance<br>`FVector3`: offset||Sets the position offset of the influence volume of the reflection probe, based on the actor position|
|GetInfluenceOffset|`ReflectionProbe`: instance|`FVector3`|Returns the position offset of the reflection probe volume|
|SetBoxProjection|`ReflectionProbe`: instance<br>`bool`: enabled||Sets if the reflection probe should use box projection|
|IsBoxProjectionEnabled|`ReflectionProbe`: instance|`bool`|Returns if the reflection probe uses box projection|
|SetCubemapResolution|`ReflectionProbe`: instance<br>`uint32`: resolution||Sets the cubemap resolution (must be a power of 2)|
|GetCubemapResolution|`ReflectionProbe`: instance|`uint32`|Returns the cubemap resolution|
|RequestCapture|`ReflectionProbe`: instance<br>`bool`: forceImmediate = false||Requests the cubemap to be updated|
|GetCubemap|`ReflectionProbe`: instance|`Texture`|Returns the last complete cubemap captured by the reflection probe|

### Operators
_This usertype has no operators_
