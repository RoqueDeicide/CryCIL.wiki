# CryMono Release Notes

## CryMono 0.3
CryMono 0.3 shipped with a major EntitySystem refactorization, allowing for entity physicalization and more.

### Highlights
* Revised EntitySystem featuring physicalization, model loading, entity flownodes and more.
* Improved C++ interfaces.

### Changelog
* Cleaned up initialization process.
* [C++] Fix: Replaced dummy memory usage 1337Kb with actual CryMono.dll + CryBrary.dll memory usage being logged after initialization.
* [mono] Upgraded to version 2.10.8.
* [C++] Added special CallMethod template to IMonoClass to easily obtain the unboxed result after calling.
* [C++] Set up initial hit / damage handling in GameDll. (SampleProject)
* [C++] Added Set/GetProperty and Set/GetField methods to IMonoClass.
* [C++] Fixed issue causing created IMonoObjects and IMonoClasses to be locked into one place in memory, causing big performance issues.
* [C++] Added garbage collection support to C++-created IMonoArrays.
* [C#] Split BaseEntity into StaticEntity and Entity classes, now includes model support.
* [C#] Expanded Entity classes to feature common callbacks.
* [C#] Added support for Entities to have property properties, instead of just field properties.
* [C#] Added default value support to EditorProperty attributes.
* [C++] Added mono::object struct for handling of unknown managed objects.
* [C#] Added support for Entity flownodes.
* [C#] Added Entity physicalization implementation.
* [C++] Moved exception handling of invoked managed methods to C++ for better handling and reliability.
* [C#] Added rudimentary Engine scriptbinds (CryPhysicalWorld, Cry3DEngine & CryRenderer)
* [C++] Removed IMonoScript, scripts are now handled using IMonoClass. (Previously only used for classes / structs constructed and handled entirely in C++)
* [C++] Improved reliability of finding methods within IMonoClass.
* [C++] Removed IMonoScriptSystem::InstantiateClass. (Utilize IMonoAssembly::InstantiateClass instead)
* [C++] Added GetCryBraryAssembly method to IMonoScriptSystem for easy access of default mono types etc.
* [C++] Removed IMonoScriptSystem::GetCustomClass. (Use IMonoAssembly::GetCustomClass instead)
* [C++] Added IMonoClass::Instantiate.
* [C++] Replaced IMonoConverter::CreateObjectOfCustomType with simplified ToManagedType method.
* [C++] Added IMonoConverter::ToClass method to easily convert managed classes and instances to IMonoClass types.
* [C#] Added support for CryScriptCompiler handling custom types inheriting from only CryScriptInstance.
* [C#] ScriptCompiler will now generate mono debug database files for discovered dll's. (For detailed stack traces)
* [C#] Initial Arduino support.
* [C#] Refactored all classes to stop abusing the Cry-prefix.

## CryMono 0.2.1
CryMono 0.2.1 was a minor update focused on resolving minor bugs as well as providing updates such as C++ documentation.

### Changelog
* GameRules will now be updated per frame.
* Added global method 'CreateMonoArray' to MonoCommon.h.
* Moved vital game rules system methods from GameDll to MonoDll.
* Updated CryMono interfaces with Doxygen-compatible comments.
* Added LoadAssembly method to IMonoScriptSystem.
* Fixed issue where Mono plugins were sometimes discarded on load.
* Renamed GameRules within CryBrary to GameRuleSystem.
* Expanded IMonoScriptSystem::GetCustomClass to support obtaining custom C# classes from custom assemblies.
* Updated ScriptCompiler to automatically utilize C# dll's within Scripts/Plugins as references when compiling .cs files within Scripts/(Entities/FlowNodes/GameRules).
* Added CryGameLibrary project to GameDll, outputs CryGameLibrary.dll to plugins for custom CryGame scriptbinds.

## CryMono 0.2
CryMono 0.2 focused on improving existing functionality and also introducing Flowgraph node creation via C#.

### Highlights
* C# Flownode creation support.
* Support for express editions of Visual Studio 2010.
* Sample GameDLL project. Large portions of Lua logic replaced with all-new C# functionality.

### Minor Features
* Added documentation within Visual Studio.
* WIP mono object network serialization support.
* New wrappers within 'mono' namespace used to easily convert mono arrays and strings to the C++ equivalent.
* Moved out C# <-> C++ object conversion utils from MonoScriptSystem to new MonoConverter class. (Accessed via MonoScriptSystem)
* Added support for custom C# class retrieval and instantiation to IMonoScriptSystem.

### Partial Changelog
The changelog below was constructed during development of CryMono 0.2, and may not be entirely accurate due to the ways of continuously expanding and fine-tuned code-bases. Note that this changelog is not complete, as we can be quite forgetful to update the changelog sometimes!

* [C#] Renamed Entity.Spawn to InternalSpawn to avoid conflicts.
* [C#] Changed Get / SetProperty in Entity from public to internal.
* [C#] Expanded player entity with health functionality.
* [C#] Moved out most logic from CompileScriptsInFolder to new CompileScripts method; for CompileScriptsInFolders method to work.
* [C#] Fixed issue where CryScript structs would be created for unnecessary types.
* [C++] Added PostInit method to IMonoScriptSystem; scriptbinds and the manager are registered / initialized here.
* [C++] Refactored ScriptBind registering to provide support for externally registered such.
* [C++] Added MonoString.h to Headers directory for use in external dll's.
* [C++] Added GetItemArray method to IMonoArray to easily obtain arrays within arrays.
* [C++] Refactored CMonoScriptSystem::RemoveScriptInstance to make sense.
* [C++] Made use of the newly refactored RemoveScriptInstance function for all scripts.
* [C++] Removed Release() functionality from IMonoScript, they are now created / deleted internally.
* [C++] Added copyright details & file information to Mono headers.
* [C#] Fixed broken CVar registering process.
* [C++] Fixed crash on closing game before logging in via the CryDevLauncher.
* [C++] Fixed possible crash where IMonoScript::CallMethod invoking a non-existent method could crash the game.
* [C#] Fixed crash triggered by attempting to instantiate a non-compiled script.
* [C#] Fixed severe issue where CryScriptCompiler.GetScriptInstanceById would always return default script instance if script was not the first to be compiled.
* [C#] Moved out main Manager.InvokeScriptFunction logic to new ScriptCompiler.InvokeScriptFunction method. 
* [C#] Merged Managed libraries Manager.dll & BaseClassLibrary.dll to glorious supreme master race CryBrary.dll.
* [C++] Added support for constructor parameters in IMonoScriptSystem::InstantiateScript.
* [C#] Updated CryPath.GetGameFolder to make use of the sys_game_folder CVar.
* [C++] Improved IMonoArray insert methods to be more easily used.
* [C++] Added functionality to insert mono types into IMonoArray's.
* [C++] Renamed MonoString.h in Interfaces folder to MonoManagedTypes, now includes mono::array type.

## CryMono 0.1
CryMono 0.1 was the first version we shipped, which included the most basic functionality needed to get started with C# scripting in CryENGINE.

### Highlights
* C# Entity & Game Rules scripting
* CryConsole logging / CVar handler.
* JIT (Just-In-Time) compiled scripts & compile to dll support.
* Sample Entity & Game Rules