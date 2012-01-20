# CryMono 0.3
CryMono 0.3 is the next major release we have planned for CryMono.

# Highlights
Secret!

# Changelog
* Cleaned up initialization process.
* [CryMono] Fix: Replaced dummy memory usage 1337Kb with actual CryMono.dll + CryBrary.dll memory usage being logged after initialization.
* [mono] Upgraded to version 2.10.8.
* [CryMono] Added special CallMethod template to IMonoClass to easily obtain the unboxed result after calling.
* [SampleProject] Set up proper hit / damage handling in GameDll.
* [CryBrary] Scripts provided in *.cs form are now scanned for usings to automatically load assembly references, if they had not already been loaded.
* [CryMono] Added Set/GetProperty and Set/GetField methods to IMonoClass and IMonoObject.