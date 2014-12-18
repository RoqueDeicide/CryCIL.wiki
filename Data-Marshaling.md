_**Data marshaling**_ is a process of moving data between parts of the program, or between the programs that use different memory models. This article focuses on marshaling between **_CLR_ (Common Language Run-Time)** and **_CRT_ (C Run-Time)** which are very close (in fact, at their core they are exactly the same). We are going to go through means of converting objects of **CIL** type into **C++** objects and vice versa, either fully or partially.

## Accessing Fields and Properties
When working with managed reference-type objects you mostly have to just access their fields and properties.

### Accessing Fields
Fields can only be accessed for reference-type objects, It is done by wrapping a reference into **IMonoHandle** object that provides methods _GetField_ and _SetField_ that allow you to get and set the fields. It is not possible to access fields of value-type objects through these methods, you have to unbox it instead.

You can also use **IMonoClass** methods of the same name, those just require you to provide a reference to an object of appropriate type, and otherwise are identical to **IMonoHandle's**.

Sample C# classes which fields we are going to access.

```cs
public class FooClass
{
    public string Text;
    public int Number;
}
public class BooClass
{
    public bool BooleanVal;
}
```

Example of working with fields:

```cpp
// Get some objects.
mono::object fooObj = GetFooObject();
mono::object booObj = GetBooObject();
// Try setting and getting fields of fooObj through IMonoHandle.
IMonoHandle *foo = MonoEnv->WrapObject(fooObj, false, false);
// Set the fields. Notice how we set value-type field.
foo->SetField("Text", ToMonoString("Some Text"));
int newNumber = 10;
foo->SetField("Number", &newNumber);
// Get fields and print a string. Should print: "Text: Some Text, Number: 10;".
const char *ntValue = ToNativeString(foo->GetField("Text"));
CryLogAlways("Text: %s, Number: %d;", ntValue, Unbox<int>(foo->GetField("Number")));
delete ntValue;

// Set and get the field through IMonoClass.
IMonoClass *booClass = ...(Get the BooClass);
// Set the field.
bool b = true;
booClass->SetField(booObj, "BooleanVal", &b);
if (Unbox<bool>(booClass->GetField(booObj, "BooleanVal")))
{
    CryLogAlways("The field is true.");
}
```

### Accessing Properties
Since properties are essentially methods, working with them has a degree of similarity to method invocation. This means that you can get and set properties not only on managed reference-type objects, but also on C++ objects that are not even defined in **CIL**! Working with properties for managed reference-type objects is exactly the same as working with fields.

Sample code:

```cpp
// Get DateTime class.
IMonoClass *dateTime = MonoEnv->CoreLibrary->GetClass("System", "DateTime");
// Create unsigned 64-bit integer.
unsigned __int64 longInteger = 1000000000000;
// Get property Hour from that integer.
int hour = Unbox<int>(dateTime->GetProperty(&longInteger, "Hour"));
// This will print 3.
CryLogAlways("%d", hour);
```