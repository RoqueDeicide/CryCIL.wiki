For teams who wish to supplement their existing C++ codebase with CryMono for scripting, some integration at the source level is needed. This guide will describe the steps necessary to load CryMono into your project. 

## Installation

### Downloading CryMono configuration & binary files

Firstly, download the latest CryMono required core files via the [Angry Boids](https://github.com/inkdev/AngryBoids) repository. On that page, extract Bin32/Plugins/mono.exe, Bin32/Plugins/mono-2.0.dll, Bin64/Plugins/mono.exe, Bin64/Plugins/mono-2.0.dll & Engine/Mono and copy them over to your local build.

## Compiling CryMono

Now, you're going to need to choose whether to download the latest stable version (Recommended for new users), or to download from our main development branch. After downloading the files above, extract the folder contained within to the Code directory of your CryENGINE installation.

### Stable versions

All previous releases of CryMono can be downloaded [here](https://github.com/inkdev/CryMono/tags).

### Development versions

To download the latest development version, follow any of the steps below:

* Check out to our main git reposistory, located at git://github.com/inkdev/CryMono.git
* Download via the web, by using the 'Download as' buttons on our [GitHub download page](https://github.com/inkdev/CryMono/downloads).

### CryMono / CryBrary

Open CryMono.sln using Visual Studio and build all projects. 

Following a successful build, CryMono.dll and CryBrary.dll should now be located in Bin32/Plugins or Bin64/Plugins depending on the platform you compiled for.

## Compiling CryGame (Integrating into the existing CryENGINE project)

First up, you need to include the CryMono headers into your game dll project. Open up the projects Property Pages, and navigate to C /C++ -> General.

Now, open up the Edit Dialog for the 'Additional Include Directories' property and add 

'..\..\CryMono\MonoDll\Headers\'.

### CryGame changes

#### Installing the Plugin SDK

See the official Plugin SDK guide, [here](https://github.com/hendrikp/Plugin_SDK/blob/master/readme.md).

### Updating CryENGINE interfaces

#### ISystem.h

1. Add after the IOutputPrintSink declaration: (struct IOutputPrintSink;)

`struct IMonoScriptSystem;`

2. Add to the end of the SSystemGlobalEnvironment struct declaration:

`IMonoScriptSystem *pMonoScriptSystem;`