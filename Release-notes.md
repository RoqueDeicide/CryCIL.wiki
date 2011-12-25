# CryMono 0.2
CryMono 0.2 is the upcoming release we have planned for CryMono. This release will focus on improving existing functionality and also introducing Flowgraph node creation via C#.

## Highlights
* C# Flownode creation support
* Support for express editions of Visual Studio 2010.

## Changelog
- Renamed Entity.Spawn to InternalSpawn to avoid conflicts.
- Changed Get / SetProperty in Entity from public to internal.
- Expanded player entity with health functionality.
- Moved out most logic from CompileScriptsInFolder to new CompileScripts method; for CompileScriptsInFolders method to work.
- Fixed issue where CryScript structs would be created for unnecessary types.
- Added PostInit method to IMonoScriptSystem; scriptbinds and the manager are registered / initialized here.
- Refactored ScriptBind registering to provide support for externally registered such.
- Added MonoString.h to Headers directory for use in external dll's.
- Added GetItemArray method to IMonoArray to easily obtain arrays within arrays.
- Refactored CMonoScriptSystem::RemoveScriptInstance to make sense.
- Made use of the newly refactored RemoveScriptInstance function for all scripts.
- Removed Release() functionality from IMonoScript, they are now created / deleted internally.
- Added copyright details & file information to Mono headers.
- Fixed broken CVar registering process.
- Fixed crash on closing game before logging in via the CryDevLauncher.
- Fixed possible crash where IMonoScript::CallMethod invoking a non-existent method could crash the game.
- Fixed crash triggered by attempting to instantiate a non-compiled script.
- Fixed severe issue where CryScriptCompiler.GetScriptInstanceById would always return default script instance if script was not the first to be compiled.
- Moved out main Manager.InvokeScriptFunction logic to new ScriptCompiler.InvokeScriptFunction method. 

# CryMono 0.1
CryMono 0.1 was the first version we shipped, which included the most basic functionality needed to get started with C# scripting in CryENGINE.

## Highlights
* C# Entity & Game Rules scripting
* CryConsole logging / CVar handler.
* JIT (Just-In-Time) compiled scripts & compile to dll support.
* Sample Entity & Game Rules