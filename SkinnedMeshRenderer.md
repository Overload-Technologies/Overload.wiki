### Description
A component responsible for skeletal animation playback and skinning runtime control.

- C++ related class: `OvCore::ECS::Components::CSkinnedMeshRenderer`
- Inherits from lua usertype: [Component](Component)

### Variables
_This usertype has no variables_

### Constructors
_This usertype has no constructors_

### Functions
|Name|Input|Output|Description|
|-|-|-|-|
|Play|`N/A`&nbsp;<br>||Starts/resumes animation playback|
|Pause|`N/A`&nbsp;<br>||Pauses animation playback|
|Stop|`N/A`&nbsp;<br>||Stops playback and resets time to start|
|IsPlaying|`N/A`&nbsp;<br>|`boolean`|Returns whether playback is active|
|SetLooping|`boolean`:&nbsp;looping<br>||Sets looping mode|
|IsLooping|`N/A`&nbsp;<br>|`boolean`|Returns whether looping is enabled|
|SetPlaybackSpeed|`number`:&nbsp;speed<br>||Sets animation playback speed|
|GetPlaybackSpeed|`N/A`&nbsp;<br>|`number`|Returns current playback speed|
|SetTime|`number`:&nbsp;timeSeconds<br>||Sets playback time in seconds|
|GetTime|`N/A`&nbsp;<br>|`number`|Returns playback time in seconds|
|GetAnimationCount|`N/A`&nbsp;<br>|`number`|Returns the number of available animation clips|
|GetAnimationName|`number`:&nbsp;index<br>|`string`|Returns clip name at index or `nil`|
|SetAnimation|`number`:&nbsp;index<br>|`boolean`|Sets active clip by index, returns `true` on success|
|SetAnimation|`string`:&nbsp;name<br>|`boolean`|Sets active clip by name, returns `true` on success|
|GetActiveAnimationIndex|`N/A`&nbsp;<br>|`number`|Returns current clip index or `nil`|
|GetActiveAnimationName|`N/A`&nbsp;<br>|`string`|Returns current clip name or `nil`|

### Operators
_This usertype has no operators_