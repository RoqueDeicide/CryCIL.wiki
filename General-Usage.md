**CryCIL** is a bridge between **CIL** code and native C++-based **CryEngine** interface. Its usage mostly consists of using built-in managed interfaces with **CryEngine** subsystems and establishing new ones.

### Initialization
When developing projects with use of **CryCIL**, the latter must be properly initialized before used. [The process of initialization](https://github.com/RoqueDeicide/CryCIL/wiki/Starting-up-and-Shutting-down) is complex and there mechanisms in place that allow coders to observe its stages while executing some of their logic. A special concept of initialization stages is available allowing sequencing of initialization process of any internal and external subsystem.

### Observation
**CryCIL** implements _Observer design pattern_ with **IMonoSystemListener** type in native code and **MonoInterface** events in managed code. They provide means of observing initialization, update and shutdown processes.

### Working with Native Code
On C++ level there is **Mono API** along with some useful extras, that make coding a bit more convenient. **Mono API** is represented by types of objects that wrap functionality of **Mono** subsystems. It allows working objects, arrays, strings, interoping with managed code through invocation of methods, getting classes, working with assemblies.

### Working with Managed Code
Managed code mostly consists of native interface and game-specific code.

### Interoperability
Establishing connection between C++ and CIL code special functionality must be used.

#### Invoking Managed Code from Unmanaged One
There are a few options:

1. _IMonoMethod::Invoke_ function - this function allows coder to invoke _**any**_ function defined in CIL, including virtual ones. It is, however, a bit costly performance-wise.
2. _IMonoMethod::UnamangedThunk_ property - Unamanaged thunks are basically function-pointers to compiled CIL code, providing very fast and quite convenient way of invocation. It does have a special drawback: You can't get a thunk of any virtual method.

#### Invoking Unmanaged Code from Managed One

1. Using _DllImport_ attribute - classic way of invoking native code, takes care of data conversion and marshalling. It is however extremely slow being about 10-30 times slower then normal invocation.
2. Using internal calls - much faster way of invocation, although it comes for a cost of having to do most of the marshalling manually. Also internal calls must be registered as such from native code, which is what **IMonoInterop** types are for.