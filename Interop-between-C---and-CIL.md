Interoperation between native and managed code consists of two parts: code invocation and data marshalling.

## Invocation

### Native from Managed
Native code can invoked either using classic and very slow method of **P/Invoke**, or using fast but less convenient internal calls.

[Read more](https://github.com/RoqueDeicide/CryCIL/wiki/Calling-Native-Code)

### Managed from Native
Calling managed code mostly involves getting the wrapper for the method, and there are two ways of actually invoking them: using fast but static unmanaged thunks, or slower but more dynamic _IMonoMethod::Invoke_ methods

[Read more](https://github.com/RoqueDeicide/CryCIL/wiki/Calling-Managed-Code)

### Data Marshalling
Data can be moved between managed and unmanaged memory using Marshal methods when working with arrays, boxing and unboxing value type instances or getting and setting fields and properties when working with managed objects.