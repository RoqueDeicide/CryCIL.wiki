Initialization stages are a mechanism that allows users to initialize their subsystems in a very specific order while giving time for other subsystems to initialize.

### Native Code
In C++ code initialization stages are a part of **IMonoSystemListener** definition, their indices are provided by _GetSubscribedStages_ implementation, while actual code is implemented in _OnInitializationStage_ method.

#### Indices
```cpp
virtual List<int> *GetSubscribedStages()
{
    // Create the list.
    List<int> *indexes = new List<int>(3);
    // Fill the list.
    indexes->Add(300);
    indexes->Add(400);
    indexes->Add(500);
    // Return the list.
    return indexes;
}
```

#### Invocation
```cpp
virtual void OnInitializationStage(int stageIndex)
{
    switch (stageIndex)
    {
        case 300:
            // Do first thing.
            break;
        case 400:
            // Do second thing.
            break;
        case 500:
            // Do third thing.
            break;
    }
}
```

#### Alternate code without switch operator
```cpp
// A simple map of pointers to functions
SortedList<int, void(*)()> FunctionMap(3);

List<int> *Example::GetSubscribedStages()
{
    // Create the list.
    List<int> *indexes = new List<int>(3);
    // Fill the list.
    indexes->Add(300);
    indexes->Add(400);
    indexes->Add(500);
    // Initialize the function map.
    FunctionMap.Add(300, FirstStage);
    FunctionMap.Add(400, SecondStage);
    FunctionMap.Add(500, ThirdStage);
    // Return the list.
    return indexes;
}

void Example::OnInitializationStage(int stageIndex)
{
    FunctionMap->At(stageIndex)();
}

void FirstStage()
{
    // Do first thing.
}

void SecondStage()
{
    // Do second thing.
}

void ThirdStage()
{
    // Do third thing.
}
```

### Managed Code
```cs
using CryCil.RunTime;

namespace Example
{
    /// <summary>
    /// Declare a class with InitializationClass attribute.
    /// </summary>
    [InitializationClass]
    public class InitClass
    {
        /// <summary>
        /// Initialization stage method are recognized with InitializationStage attribute.
        /// </summary>
        [InitializationStage(350)]
        public static void CustomSetup(int stageIndex)
        {
            
        }
        /// <summary>
        /// You can put multiple InitializationStage attributes onto one method allowing the same code to be executed during multiple stages.
        /// </summary>
        [InitializationStage(450)]
        [InitializationStage(550)]
        public static void SomeMoreCustomSetup(int stageIndex)
        {
            
        }
    }
}
```

### Order of Invocation
Above C++ and C# code declares 6 initialization stages with indices 300, 350, 400, 450, 500, 550. Here is the order of their invocation:

1. 300: Native code.
2. 350: CustomSetup.
3. 400: Native code.
4. 450: SomeMoreCustomSetup.
5. 500: Native code.
6. 550: SomeMoreCustomSetup.