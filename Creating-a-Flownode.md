Flownodes are what make up the visual scripting component of CryENGINE3; each node has a set of input and output ports that receive and send data respectively. They can range from simple helper tasks (Math:Add takes two numbers and outputs the sum) to complex game-specific features.

Basic Class Setup

In CryMono, your custom flownodes need to derive from the FlowNode class and be decorated with the FlowNode attribute. The bare minimum for your custom node to function is therefore as follows:

[FlowNode(UICategory = "MyCategory", Description = "A useless node", Category = FlowNodeCategory.Approved)]
public class MyNode: FlowNode
{
 
}
Whilst not enforced by the compiler, it's considered good practice to keep your flownode scripts stored under Game/Scripts/FlowNodes/ and in an appropriate subfolder. Any flownodes in C# files (using the .cs extension) will automatically be included by the compiler. For example, a Math:Multiplier node might be saved as Game/Scripts/FlowNodes/Math/Multiplier.cs.

Ports

The supported types when working with flownode ports are as follows:

bool
int
float
string
Vec3
Outputs
Output ports are defined as instances of either OutputPort or OutputPort<T> decorated with the Port attribute. The Name and Description properties are used by the UI.

[Port(Name = "Activated Output", Description = "")]
public OutputPort activatedOutput { get; set; }
 
[Port(Name = "Int Output", Description = "")]
public OutputPort<int> intOutput { get; set; }
They are fired as follows:

activatedOutput.Activate();
 
intOutput.Activate(1);
Inputs
Input ports are defined as instance functions with either no parameters or a single parameter and decorated with the Port attribute. The parameter defines the type of the input; if no parameter is provided, the input port is a void port and serves as just a trigger. As an example, an input port using the float type:

[Port(Name = "Float Input", Description = "Our float value")]
public void FloatInput(float value) { }
The function is executed whenever another node with a connection to the port triggers it.

You can retrieve the value of an input port by using GetPortValue(MyPort) or the specific GetPortFloat(MyFloatPort) etc functions.

Enums
As of version 0.5, input ports are supported. The code below serves as an example of generating a input port giving the user a choice of three options within the Editor.

enum MyEnum
{
	First = 10,
	Second = 20,
	Third = 30
} 
 
[Port(Name = "Enum Input")]
public void EnumInput(MyEnum enum) {}
Targetting Entities
To allow your node to target an entity, to for example get its Id, use the HasTargetEntity property in the FlowNode attribute as below:

[FlowNode(Name = "GetId", UICategory = "Entity", HasTargetEntity = true)]
public class TargetEntityDemo : FlowNode
{
	[Port]
	public void Get()
	{
		var targetEntity = TargetEntity;
		if(targetEntity != null)
			EntityIdOutput.Activate(targetEntity.Id);
	}
 
	[Port]
	public OutputPort<EntityId> EntityIdOutput { get; set; }
} 


Example Node

This node reimplements multiplication in C#. It will be displayed in the Flowgraph Editor as CSharpMath:Multiplier.

using CryEngine;
 
[FlowNode(UICategory = "CSharpMath", Description = "Reimplementation of multiplication in C#", Category = FlowNodeCategory.Approved)]
public class Multiplier : FlowNode
{
	[Port(Name = "Activate", Description = "Do the maths")]
	public void Activate()
	{
		answerOutput.Activate(GetPortFloat(LeftSide) * GetPortFloat(RightSide));
	}

	[Port(Name = "Left Side", Description = "The left side of the calculation")]
	public void LeftSide(float value) { }

	[Port(Name = "Right Side", Description = "The right side of the calculation")]
	public void RightSide(float value) { }

	[Port(Name = "Answer", Description = "Get the answer")]
	public OutputPort<float> answerOutput { get; set; }
} 
