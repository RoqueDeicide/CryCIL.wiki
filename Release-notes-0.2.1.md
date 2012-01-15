# CryMono 0.2.1
CryMono 0.2.1 was a minor update focused on resolving minor bugs as well as providing updates such as C++ documentation.

# Changelog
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