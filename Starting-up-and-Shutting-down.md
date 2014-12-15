**CryCIL**'s life-cycle program-wise is quite self-sufficient, however there are two processes that need to be triggered from outside of it: initialization and shutdown.

# Initialization
Initialization process requires a pointer to **IGameFramework** along with an optional pointer to a list of initial event listeners. This means that initialization needs to be triggered after **CryAction** library is loaded and **IGameFramework** implementation is initialized, and after all required listeners (if any) are ready to observe **CryCIL** initialization.

## Preparation
All initialization/shutdown processes are best to be triggered from **GameStartup** class implementation.

### Fields
You will need **GameStartup** object to store a pointer to **MonoInterface.dll** handle, which is done by adding **HMODULE** field at the end of the list of all fields, placing it in the middle will cause errors, since not all **CryEngine** modules can be made aware of any changes that you make to it.

**Sample Code:**

```cpp
// In GameStartup.h file.
class CGameStartup : public IGameStartup, public ISystemEventListener
{
    // A bunch of declarations.
private:
    // A list of default fields.

    HMODULE monoInterfaceDll;      // Pointer to MonoInterface.dll in memory.
};
```

### Initialization trigger
First, you need to include **CryCilHeader.h** file into **GameStartup.cpp**, and you have to make sure that this file is only included into one cpp file in your module.

Inclusion of aforementioned file provides you a nice and convenient function _InitializeCryCil_ that returns **HMODULE** that you can assign to a field we defined above. Its first argument is a pointer to **IGameFramework** implementation, which means that _InitializeCryCil_ must be invoked from **GameStartup::Init** function after **IGameFramework** object is initialized. Before invocation you can also create a list of listeners that you want to be able to observe entirety of **CryCIL** initialization process the pointer to which you can pass as a second argument or you can pass null pointer.

**Sample Code:**

```cpp
#include <CryCilHeader.h>

IGameRef CGameStartup::Init(SSystemInitParams &startupParams)
{
    // Initialize framework. This code is taken from sample code that comes with SDK.
    if (!InitFramework(startupParams))
    {
        return 0;
    }
    if (provideListeners)
    {
        // Initialize a list of listeners.
        List<IMonoSystemListener *> listeners(numberOfListeners);
        // Add your listeners. Make sure that each listeners won't be deleted arbitrarily.
        ...
        // Invoke initialization function with pointer to listeners.
        this->monoInterfaceDll = InitializeCryCil(this->m_pFramework, &listeners);
    }
    else
    {
        // Invoke initialization function without a pointer to listeners.
        this->monoInterfaceDll = InitializeCryCil(this->m_pFramework, nullptr);
    }
}
```

### Shutdown trigger
When the game is closing **CryCIL** must be notified about. It is done through invoking _Shutdown_ method of **MonoEnv** object that is defined in **CryCilHeader.h** file and initialized in _InitializeCryCil_ function. Invocation should be done in **GameStartup** object's destructor.

**Sample Code:**

```cpp
CGameStartup::~CGameStartup()
{
    if (MonoEnv)              // Check if the variable is initialized.
    {
        MonoEnv->Shutdown();
        this->monoInterfaceDll = nullptr;
    }
}
```

You might have noticed that **MonoInterface.dll** handle is not used anywhere, that is because its original purpose ended up being a source of errors. It is only a matter of style to keep the handle.