Interoperation between native and managed code consists of two parts: code invocation and data marshalling.

## Invocation

### Native from Managed

#### P/Invoke
**Platform Invoke** is quite convenient way of invocation since it allows automatic data marshalling. It requires native code to be represented by a function declared with *__declspec(dllexport)* attribute. In order to expose it to managed code, a wrapper function must be declared in any class as a static function with _extern_ keyword and **DllImport** attribute that designates calling convention, location (name of the external DLL where native function is defined or **__Internal** if native function must be looked up inside the process).

It is highly recommended to declare native functions that are to be exported as C functions. This will prevent compiler from changing the name of the function.

Bear in mind that **P/Invoke** is extremely inefficient with resources, don't use it in situations where high performance is required. Also not that extra managed objects can be created on each call, which means that you need avoid them at all costs when working with loops in indefinite length (game loop for instance).

**Sample code:**
* C++ code:
  
  ```cpp
  extern "C"
  {
      __declspec(dllexport) const char *GetUtf8Text(const wchar_t *utf16text)
      {
          return DoSomeStuff(utf16text);
      }
  }
  ```
* C# code:
  
  ```cs
  internal static class TextUtils
  {
      [DllImport("__Internal", CallingConvention = CallingConvention.Cdecl)]
      [return: MarshalAs(UnmanagedType.LPStr)]
      extern internal static string  GetUtf8Text([MarshalAs(UnmanagedType.LPWStr)] string utf16text);
  }
  ```