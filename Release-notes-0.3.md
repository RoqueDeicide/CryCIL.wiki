# CryMono 0.3
CryMono 0.3 is the next major release we have planned for CryMono.

# Highlights
Secret!

# Changelog
* Cleaned up initialization process.
* [C++] Fix: Replaced dummy memory usage 1337Kb with actual CryMono.dll + CryBrary.dll memory usage being logged after initialization.
* [mono] Upgraded to version 2.10.8.
* [C++] Added special CallMethod template to IMonoClass to easily obtain the unboxed result after calling.
* [C++] Set up proper hit / damage handling in GameDll. (SampleProject)
* [CryBrary] Scripts provided in *.cs form are now scanned for usings to automatically load assembly references, if they had not already been loaded.
* [C++] Added Set/GetProperty and Set/GetField methods to IMonoClass and IMonoObject.
* [C++] Fixed issue causing created IMonoObjects and IMonoClasses to be locked into one place in memory, causing big performance issues.
* [C++] Added garbage collection support to C++-created IMonoArrays.
* [C#] Split BaseEntity into StaticEntity and Entity classes, now includes model support.
* [C#] Expanded Entity classes to feature common callbacks.
* [C#] Added support for Entities to have property properties, instead of just field properties.