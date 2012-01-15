## The Basics
To start off, we need a C# file for this entity. Entity scripts are stored under `SDK\Game\Scripts\Entities` (future feature: subfolders will define the entity's category).

To access the `BaseEntity` parent class from which entities must derive, you need to import the CryENGINE library which includes our base class library. To do this, add `using CryEngine;` to the beginning of the file.

Now, write your class definition. Your class also needs to use the `[Entity]` attribute to define additional entity metadata. If you are deriving directly from `BaseEntity`, your file should now look like this:

    using CryEngine;

    [Entity(Category="TestCategory", EditorHelper="Editor/Objects/anchor.cgf", Icon="", Flags=EntityClassFlags.Default)]
    public class MyEntity : BaseEntity
    {

    }


## Adding properties
Most entities require data. You can use public fields with an `[EditorProperty]` attribute (properties will be added in a future update) to register your entity property with the entity system.

`[EditorProperty]` has a named Type parameter that takes a member of the `EntityPropertyType` enum to define special CryENGINE data types. If this is not defined, the underlying field type will be used. The currently supported list of types is as follows:

**Basic Types**

* int
* float
* string
* Vec3

**Special Types**

* File
* Object
* Texture
* Sound
* Dialogue

Numerical types support optional constraints through the Min and Max attributes of `[EditorProperty]`. All editor properties support the Description property, which can be used to provide helpful information inside Sandbox to designers.
### Property Examples

A basic string:

    [EditorProperty]
    public string myTextProperty;

A float value that can't be negative with a cap of 9001:

    [EditorProperty(Min=0, Max=9001)]
    public float constrainedNumber;

A string value that actually represents the path to a mesh:

    [EditorProperty(Type=EntityPropertyType.Object)]
    public string objectSelector;

A vector that gives the designer some additional information inside Sandbox:

    [EditorProperty(Description="The entity will seek targets using this location as a starting point")]
    public Vec3 targetLocation;

**A bug in the current release means that boolean types are not supported. Consider using an integer limited to 0 and 1 to replicate boolean functionality.**

## Overrideable Functions
* `void OnSpawn()` - called when the entity is spawned.
* `bool OnRemove()` - called when an attempt to remove the entity is made. If the entity is in a state whereby removing it would cause issues (ie, an ongoing operation), return false to disallow the attempt.
* `void OnUpdate()` - called once per frame.

## Notes
At present, all entities are spawned within the Default category in Sandbox. This is not by design and will hopefully be corrected soon.