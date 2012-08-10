Most entities will need to include designer-editable values; these allow for quick adjustment or indeed a complete change in an entity's behaviour. Properties can be adjusted from within the Sandbox editor.

To define a property, simply add either an instance field or property that uses the EditorProperty attribute. Properties are useful when you have logic that needs to be executed whenever the value is accessed or changed. The supported datatypes are as follows:

* int
* float
* string
* boolean
* Vec3

This is what a basic editable integer will look like:

`[EditorProperty]
public int myIntegerField;`

Please bear in mind that by default, numeric types are restricted to a value from zero to 100. To unlock this and define your own slider ranges, please see the advanced section below.

## Advanced Properties

As well as the basics mentioned above, we also support some more complex CryENGINE-specific types, and we include some optional extra tricks with the EditorProperty attribute.

If you need to define your own custom range for a numeric value, you can use the Min and Max properties of the attribute:

`[EditorProperty(Min = -1000, Max = 1000)]
public int integerWithRange;`

We support a range of types that piggyback on the string type using the EntityPropertyType enum, which includes the following members:

* File (any file in the game directory)
* Object (a .cgf/.cga/.cdf model)
* Texture
* Sound
* Dialogue

To define a model selector that automatically loads a model for your entity, you might use the following code:

`[EditorProperty(Type = EntityPropertyType.Object)]
public string Model { get { return GetObjectFilePath(); } set { LoadObject(value); } }`

Finally, the DefaultValue attribute can be used to assign a value to your entity's property when it's first placed in the game world.

NB: This is not type safe due to C# attribute restrictions.

`[EditorProperty(Type = EntityPropertyType.Object, DefaultValue="Objects/Characters/Dragon/Dragon.cdf")]
public string Model { get { return GetObjectFilePath(); } set { LoadObject(value); } }`