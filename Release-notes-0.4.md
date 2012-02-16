# CryMono 0.4
CryMono 0.4 is the next major release we have planned for CryMono.

# Highlights
* Realtime Scripting functionality - No need to restart the Editor for the majority of C# changes, scripts will be reloaded and ready to be used automatically!
* Vastly improved documentation to provide support for the growing userbase.
* Automatic script assembly reference location system - Scans through *.cs files for usings, and automatically inludes the necessary assembly.
* InputSystem - CryENGINE actionmap C# interface.
* Basic Engine scriptbinds - Easy access to the viewport, ray intersections and more.

# Changelog
* [C++] Removed IMonoAutoRegScriptbind.
* [C++] Added Release methods to all mono object wrappers. (IMonoObject, IMonoArray..)
* [C#] Reworked Player implementation to support updating and serialization.
* [C++] Fixed possible crash in CScriptBind_GameRules::SpawnPlayer.
* [C#] Added DisconnectionCause enum to be used in BaseGameRules.OnDisconnect.
* [C#] Fixed crash on spawning C# entities lacking properties.
* [C#] Refactored CryGameLibrary SpawnPlayer functionality to return null iF EntityId is 0.
* [C#] Added hit / collision callbacks for entities.
* [C#] Fixed various errors and memory leaks in ScriptCompiler.cs.
* [C#] Fixed crash caused by colliding with C# entities.
* [C++] Removed IMonoClass::GetScriptType.
* [C++] Added IMonoScriptSystem::Reload method to initialize a full script reload.
* [C++] Added check for an existing entity class with the same name prior to registering a new mono entity class.
* [C#] Added new CryEngine.Math & Converter util classes.
* [C++] Refactored CallMonoScript methods to avoid repeated IMonoObject usage.
* [C++] Removed generic insert vector method from MonoArray interface.
* [C#] Added new Quat type.
* [C#] Overlooked and fixed methods in FlowNode / StaticEntity which shouldn't be viewable from outside the class itself.
* [C++] Re-ordered IMonoAssembly::InstantiateClass parameters to fit with other similar methods.
* [C#] Reorganized CryBrary project filters.