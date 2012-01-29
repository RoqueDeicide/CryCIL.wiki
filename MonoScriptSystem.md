# Overview
The Mono script system is the entry point of CryMono, is responsible for initializing and managing the mono runtime.

# Script Compiler
The script compiler is contained within CryBrary.dll and is used to compile and store script types / instances.

## Scanning and compiling types
The ScriptCompiler will search through a number of locations by default;

* Scripts\Entities
* Scripts\FlowNodes
* Scripts\GameRules
* Plugins

The first three folders contain non-compiled source in .cs files, and are searched for scripts during Mono initialization. When scripts are found, they are loaded and registered if necessary.

The Plugins directory serves as a way for developers to easily distribute pre-compiled managed code assemblies. If you have compiled a C# dll containing your custom logic, simply drop it into the Plugins folder and it will be loaded on startup.