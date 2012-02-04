# CryMono 0.3
CryMono 0.3 shipped with a major EntitySystem refactorization, allowing for entity physicalization and more.

# Highlights
* Revised EntitySystem featuring physicalization, model loading, entity flownodes and more.
* Improved C++ interfaces.

# Changelog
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