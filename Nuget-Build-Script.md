This page documents the nuget build scripts for OpenTK.

The nuget scripts can be found under opentk/Installers/Nuget/ and can be invoked either through the IDE or from a terminal.

To generate nuget packages through an IDE:
 1. Switch to the Release configuration
 2. Right-click and build the Build.Installer.Nuget project
 3. The generated .nupkg files will be placed in the root directory of the solution.

To generate nuget packages from a terminal, type the following lines:

```
(on .Net/Windows)
msbuild OpenTK.sln /p:Configuration=Release
msbuild Installers/Nuget/Build.Installer.Nuget.csproj /p:Configuration=Release
```
```
(on Mono)
xbuild OpenTK.sln /p:Configuration=Release
xbuild Installers/Nuget/Build.Installer.Nuget.csproj /p:Configuration=Release
```
Nuget packages are automatically built as part of the [Nsis] build configuration. 

The Build.Installer.Nuget.csproj build script works like this:
 1. it copies the necessary .dll, .dll.config, .xml files from the build directory (opentk/Binaries/OpenTK/Release) to a temporary directory (opentk/Installers/Nuget/lib/net20)
 2. it invokes nuget pack on each .nuspec file under opentk/Installers/Nuget
 3. it copies the resulting .nupkg files to the root directory of the solution