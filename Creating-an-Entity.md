Entities make up the bulk of the game world in the CryENGINE; they allow you to create anything from simple static rocks to complex AI.

Basic Class Setup

In CryMono, your custom entities need to derive from the Entity class. The bare minimum for your custom entity to function is therefore as follows:

public class MyEntity : Entity
{
 
}
Whilst not enforced by the compiler, it's considered good practice to keep your entity scripts stored under Game/Scripts/Entities/ and in an appropriate subfolder. Any entities in C# files (using the .cs extension) will automatically be included by the compiler. For example, a Dog entity might be saved as Game/Scripts/Entities/Animals/Dog.cs.

Entity Properties

Most entities will need to include designer-editable values; these allow for quick adjustment or indeed a complete change in an entity's behaviour. Properties can be adjusted from within the Sandbox editor.

To define a property, simply add either an instance field or property that uses the EditorProperty attribute. Properties are useful when you have logic that needs to be executed whenever the value is accessed or changed. The supported datatypes are as follows:

int
float
string
boolean
Vec3
This is what a basic editable integer will look like:

[EditorProperty]
public int myIntegerField;
Please bear in mind that by default, numeric types are restricted to a value from zero to 100. To unlock this and define your own slider ranges, please see the advanced section below.

Advanced Properties
As well as the basics mentioned above, we also support some more complex CryENGINE-specific types, and we include some optional extra tricks with the EditorProperty attribute.

If you need to define your own custom range for a numeric value, you can use the Min and Max properties of the attribute:

[EditorProperty(Min = -1000, Max = 1000)]
public int integerWithRange;
We support a range of types that piggyback on the string type using the EntityPropertyType enum, which includes the following members:

File (any file in the game directory)
Object (a .cgf/.cga/.cdf model)
Texture
Sound
Dialogue
To define a model selector that automatically loads a model for your entity, you might use the following code:

[EditorProperty(Type = EntityPropertyType.Object)]
public string Model { get { return GetObjectFilePath(); } set { LoadObject(value); } }
Finally, the DefaultValue attribute can be used to assign a value to your entity's property when it's first placed in the game world.

NB: This is not type safe due to C# attribute restrictions.

[EditorProperty(Type = EntityPropertyType.Object, DefaultValue="Objects/Characters/Dragon/Dragon.cdf")]
public string Model { get { return GetObjectFilePath(); } set { LoadObject(value); } }
Callbacks

These functions can be overridden in your custom entities.

void OnSpawn() - Called when this entity has finished spawning. The entity has been created and added to the list of entities.
bool OnRemove() - Called when the entity is being removed. Return true to allow removal, false to deny. Useful if you need to ensure an entity isn't removed when a resource is still in use.
void OnReset(bool enteringGame) - Called when resetting the state of the entity in Editor.
void OnStartGame() - Called when the game is started (games may start multiple times).
void OnStartLevel() - Called when the level is started.
void OnCollision(EntityId targetEntityId, Vec3 hitPos, Vec3 dir, short materialId, Vec3 contactNormal) - Called on entity collision.
Sample Rigidbody Entity

To demonstrate some of the systems that entities can take advantage of, we've included this piece of sample code that uses some the features as mentioned above. When loaded by the engine, this entity will be a fully physicalised object with properties that you can edit in Sandbox. Please note that this sample uses physics features that are outside the scope of this article.

using CryEngine;
 
public class Rigidbody : Entity
{
	[EditorProperty(Type = EntityPropertyType.Object, DefaultValue="Objects/Default/primitive_sphere.cgf")]
	public string Model { get { return GetObjectFilePath(); } set { LoadObject(value); } }

	[EditorProperty]
	public float Mass { get { return Physics.Mass; } set { Physics.Mass = value; } }

	protected override void OnReset(bool enteringGame)
	{
		Physics.Type = PhysicalizationType.Rigid;
	}
}
