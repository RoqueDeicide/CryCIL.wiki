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

### Recognized types
The ScriptCompiler will automatically load, register and store a specific set of types, and will later on allow these to be instantiated using (C++) IMonoScriptSystem::InstantiateScript.

The types recognized are listed below;

* BasePlayer

Classes found inheriting from BasePlayer will be stored and registered using ActorSystem.RegisterActorClass.

* StaticEntity

Basic entity implementation, will be automatically stored and registered on startup.

* Entity

Sophisticated and more performance demanding entity, based on StaticEntity. Allows for more advanced behaviour such as velocity.

* BaseGameRules

Basic game rules implementation; will automatically be registered if found.

* CryScriptInstance

Classes inheriting from CryScriptInstance and not any of the types above will be stored, but not loaded. This allows for usage of CryMono methods for instantiating and managing types via C++ for custom types.
