Initialization stages are a mechanism that allows users to initialize their subsystems in a very specific order while giving time for other subsystems to initialize.

## Declaration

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