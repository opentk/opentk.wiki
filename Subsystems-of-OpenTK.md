
#### Details of each subsystem
##### OpenTK.Math
This is OpenTK's mathematical subsystem. Vectors, matrices, trigonometry, you name it. OpenTK.Math is the foundation for the rest of the library's mathematical operations, and is vital to the graphics and sound subsystems.

##### OpenTK.Audio
*Current adopter:* @Nihlus <jarl.gullberg@gmail.com>

The audio subsystem exposes API to play and record sound in 3D space. At present, it uses OpenAL to do so. It's one of the more decoupled subsystems, and as such, it's already been broken out of the legacy code.

At present, it serves as a concept implementation of a subsystem using ADL, and needs both review, testing, and discussion from anyone adopting a subsystem.

##### OpenTK.Graphics
This subsystem is the biggest and most widely used of them all. Our graphics subsystem exposes various graphics APIs to the end user, allowing them to draw things to their heart's content.

The graphics subsystem can be considered one of the most operation critical ones, and we'll need multiple people to adopt the various profiles inside of it. In the future, we also hope to exposed Vulkan as
an available API under this subsystem.

##### OpenTK.OpenGL
This subsystem contains, in separate namespaces, OpenGL APIs for the various versions in the main OpenGL specification.

##### OpenTK.GLES
Much like OpenTK.OpenGL, this subsystem contains a similar layout, but for OpenGL ES.

##### OpenTK.GLSC
Much like OpenTK.OpenGL, this subsystem contains a similar layout, but for OpenGL SC. Being that it wraps a security critical API, this package should mirror security and safety stringency.

##### OpenTK.Vulkan
Much like OpenTK.OpenGL, this subsystem contains a similar layout, but for Vulkan.

##### OpenTK.EGL
This subsystem is a supporting subsystem for the native windowing system, abstracting away X11, WGL, and CGL under one common umbrella.

##### OpenTK.Compute
_Current adopter:_ @DylanFPS dmp9biz@gmail.com

The Compute subsystem exposes OpenCL to the end user. It has never been completed, and only generic scaffolding exists to support it. It is a low-priority subsystem, but would be nice to finally implement.

##### OpenTK.Input
Input is a vital component of any game or graphical application, and as such OpenTK has traditionally exposed certain controls for accepting user input. They have, however, been tightly tied into the platform's windowing system, and we'd like to explore the possibility of offering an abstraction over this to decouple ourselves from the underlying platform.

##### OpenTK.NT
*Current adopter:* @FreezyLemon <email needed>
One of the platform subsystems. This subsystem provides bindings for internal use to the Windows NT kernel.

##### OpenTK.Mac
One of the platform subsystems. This subsytem provides bindings for internal use to the Macintosh operating system.

##### OpenTK.Cocoa
Windowing is an integral part of providing graphics capabilities, and we have multiple subsystems that deal with this. For Mac devices, we have the Cocoa bindings that allow us to interact with and expose windowing capabilities to the user.

##### OpenTK.Linux
One of the platform subsystems. This subsystem provides bindings for internal use to the Linux kernel.

##### OpenTK.X11
Windowing is an integral part of providing graphics capabilities, and we have multiple subsystems that deal with this. For Linux and some Mac devices, we have the X11 bindings that allow us to interact with and expose windowing capabilities to the user.

##### OpenTK.SDL
Another windowing and input backend. We may want to drop this in favor of another external library in the future, but as it is, we have it in the code already,

#### OpenTK.Bind
This subsystem is part of a suite of supporting tools that help us work with OpenTK. The binder consumes API specifications in XML format, and generates C# source code that the rewriter later uses to create working implementations.

Being an internal subsystem, it is not packaged for public use.

##### OpenTK.Rewrite
The rewriter is one of the more arcane parts of the library, and it acts as a secondary compilation step where it manipulates the IL of the compiled assembly, creating custom optimized implementations of the methods the binder has generated. It utilizes indirect calling and some lesser-known techniques to support various forms of generics.

In the future, we're looking to deprecate the rewriter altogether, and use AdvancedDLSupport to eliminate the extra compilation step and support more use cases. The library is developed by one of OpenTK's maintainers (@Nihlus), and as such we can directly influence available features in it to suit our use case.

Being an internal subsystem, it is not packaged for public use.

##### OpenTK.Translate
The translator takes the raw API definition from a source (typically the Khronos repository) and translates them into a common format used by the binder. At present, it rolls a lot of the translation itself, and would benefit from XSD and a more modern way of transforming XML from one format to another.

Being an internal subsystem, it is not packaged for public use.

##### OpenTK.Core
The Core subsystem is the shared hub of code that all subsystems have access to. This includes things like exceptions, abstract base classes that multiple systems use, instantiation patterns, et cetera. The Core subsystem should not depend on any other subsystem, and should be safe to include in any project.

It is meant for internal use, and shouldn't be installed by users directly.