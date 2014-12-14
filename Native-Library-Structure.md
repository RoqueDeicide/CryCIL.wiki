## API Header Files
There 2 main header files that are used when interacting with **CryCIL**:

1. **IMonoInterface.h** - Defines all interfaces that use virtual dispatch to allow communication with **CryCIL** from any DLL within **CryEngine** process.
2. **CryCilHeader.h** - Defines a convenient global function _InitializeCryCil_ that does all actions needed to make **CryCIL** work with **CryEngine**.