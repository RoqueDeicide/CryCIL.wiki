# CryMono 0.3
CryMono 0.3 is the next major release we have planned for CryMono.

# Highlights
Secret!

# Changelog
* [C++] Removed InsertArray & InsertString methods in IMonoArray; Insert should now be used for all object types.
* [C++] Moved GameRulesSystem-specific scriptbinds from GameDll to MonoDll (These should always be present, we can't rely on GameDll's implementing them.