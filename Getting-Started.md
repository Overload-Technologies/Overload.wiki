# 1. Getting Overload
The first thing to do is oviously getting Overload. There are two alternatives: building Overload from sources.

### 1.1. From Sources
Compiling Overload sources requires using Visual Studio 2019.
You'll need to clone the repository and open the .sln file located in `Sources\Overload\Overload.sln`. Building the sources should be pretty fast forward, make sure you do not re-target the project to another MSVC version. Try to stick with the v142 platform toolset. Build all projects and if not already, define `OvEditor` as your startup project.

### 1.2. From a Release build
You can download a release by checking the [releases list](https://github.com/adriengivry/Overload/releases).

# 2. Glossary
Here are some terms that you'll encounter while using or reading about Overload.

|Term|Definition|
|----|----------|
|Window|As the Overload editor is fully modulable, it is possible to undock or move around parts of the editor. We will call these parts Window|
|Actor|Any entity with components in Overload is called an actor. Actors are part of a scene|
|Scene|A scene in Overload is a collection of actors. It can be serialized to XML format to be loaded another time by the editor or the game|
|Mesh|A mesh is a set of vertices and indices. You can't manipulate meshes directly from the editor|
|Model|Models are collections of meshes. Each model can be composed of multiple meshes. They directly represent a model file (fbx, obj...). They can be spawned into a scene|
|Material|Materials in Overload are assets that associate a shader with a set of settings. They define how the shader should be used for a particular effect|
|Asset Metadata|Some assets can carry metadata. This metadata is a set of settings that will influence the way this asset should be loaded|

# 3. Project Hub
The first window you'll see when launching Overload is the Project Hub. Basically, the Project Hub is a place where you can create new projects or open a new project. Projects that has already been opened will get displayed in a list.
For the guide next steps, we will assume that you have created a new project.

![image](https://user-images.githubusercontent.com/33324216/84580417-ca63c780-ada4-11ea-9665-3b7ce208e3aa.png)

# 4. Editor Layout
Let's now take a look at the **editor**!

When launching Overload for the first time, you should have an editor layout similar to this one:

![image](https://user-images.githubusercontent.com/33324216/84580498-7d342580-ada5-11ea-9d28-8c6f786dfa89.png)
Actually, only a few editor windows will be opened when you'll launch the editor. You can open additional windows by clicking the `Window` menu in the top bar (AKA menu bar).

Let's dive into those windows:
### 4.1. Scene View
The Scene View can be considered as the main view of Overload editor. It will give you a real-time feedback of what is happening in your current scene. This window is necessary to create your scene (Placing and moving objects).

You can freely move in this view using these controls:
| Action | Input |
| ------ | ----- |
| Rotate the camera | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> |
| Zoom in/out | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Wheel.png" width="50"> |
| Move camera Forward | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> **+** <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_W.png" width="50"> |
| Move camera Backward | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> **+** <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_S.png" width="50"> |
| Move camera Left | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> **+** <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_A.png" width="50"> |
| Move camera Right | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> **+** <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_D.png" width="50"> |
| Move camera Up | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> **+** <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_E.png" width="50"> |
| Move camera Down | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Right.png" width="50"> **+** <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Q.png" width="50"> |
| Orbit around selection | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Alt.png" width="50"> + <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Mouse_Middle.png" width="50">
| Move to selection | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_F.png" width="50"> |
| Move to selection (From Top) | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Arrow_Up.png" width="50"> |
| Move to selection (From Bottom) | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Arrow_Down.png" width="50"> |
| Move to selection (From Left) | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Arrow_Left.png" width="50"> |
| Move to selection (From Right) | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Arrow_Right.png" width="50"> |
| Move to selection (From Front) | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Page_Up.png" width="50"> |
| Move to selection (From Back) | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Page_Down.png" width="50"> |
| Delete selection | <img src="http://adrien-givry.com/controls/Keyboard%20&%20Mouse/Light/Keyboard_White_Del.png" width="50"> |

### 4.2. Game View
The Game View, like the Scene View, reflects what is happening in your scene, but only from a fixed camera, which correspond to your game main camera. The editor will automatically focus the Game View when playing the scene

### 4.3. Toolbar
A simple window providing some controls onto your scene. It allows you to play, pause, resume, step, and refresh your lua behaviours.

### 4.4. Asset Browser
You'll find there your project file hierarchy. Any file in your project should be placed into `Assets` or `Scripts`. You can create/move/delete files there. Plenty actions are available for each different file type (Accessible by right-clicking onto a file). A lot of editor fields and windows can take an asset as input (Texture, Scene, Shader...), the Asset Browser allows you to drag and drop these assets.

### 4.5. Hierarchy
The Hierarchy window shows the current scene hierarchy with relations between actors. You can select/rename/delete/move/create actors in this view.

### 4.6. Inspector
In the Inspector, you'll be able to view and edit the currently selected actor. Adding, tweaking and removing components, changing actor settings (Name, tag, activation state...).

### 4.7. Console
As a way to communicate with you, the user, Overload is using logs. These logs (Information, Warnings, Errors), will be found into the console.

### 4.8. Profiler
The profiler will help you identifying bottlenecks in your games. It will show you timings of key modules of the engine, such as the physics system, the scripting system or the renderer.

### 4.9. Hardware Info
This window will show you some information about your hardware (CPU, GPU and RAM usage).

### 4.10. Asset View
The Asset View is useful to preview assets. You can drag and drop textures, models and materials to this view to preview them.

### 4.11. Help
Contains information about editor controls.

### 4.12. Project Settings
This window contains every settings related to the current project you are working on. You can setup various things there, such as Graphics API settings, physics settings, startup scene...

### 4.13. Material Editor
The Material Editor is a window in which you'll be able to edit your materials. From the attached shader to the parameters values, the visual appearance of your game is determined by how you configure your materials.

### 4.14. Asset Metadata Editor
This window let you edit the metadata attached to an asset. In order to edit the metadata of an asset, you should right click onto this asset, and select `Edit metadata` (This option won't be shown if the selected asset cannot carry metadata).