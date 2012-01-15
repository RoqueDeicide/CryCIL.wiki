## The Basics

To begin, we need a C# file for this node. FlowNode scripts are stored under `engine\Game\Scripts\FlowNodes`.

To access the `BaseFlowNode` parent class from which all nodes must derive, you need to import the CryENGINE library which includes our base class library. To do this, add `using CryEngine;` to the beginning of the file.

Now, write your class definition. Your class also needs to use the `[FlowNode]` attribute to define additional node metadata. If you are deriving directly from `BaseFlowNode`, your file should now look like this:

<pre>
using CryEngine;

[FlowNode(UICategory = "Samples", Category = FlowNodeCategory.Approved, Description = "Does awesome Mono things")]
public class SampleNode : BaseFlowNode
{

}
</pre>

## Adding Outputs

Output ports are defined as static integer fields decorated with the `[OutputPort]` attribute, which requires a type declaration from the `NodePortType` enum.

### Output Examples

**A void output** (sends no value, can be thought of as "just a trigger")

<pre>
[OutputPort(Name = "Activated", Description = "", Type = NodePortType.Void)]
public static int activatedOutput;
</pre>

**An integer output**

<pre>
[OutputPort(Name = "Activated", Description = "", Type = NodePortType.Int)]
public static int integerOutput;
</pre>

### Calling Outputs

Outputs are called through `ActivateOutput(ouputId, value)`. This is not type safe, so ensure you're sending the correct values to the correct ports.

## Adding Inputs

Input ports are defined as functions decorated with the `[InputPort]` attribute, and must have either one of the following types as a the sole parameter, or accept no arguments:

* int
* float
* bool
* string
* Vec3

## Input Examples

**A void input** (takes no arguments, can be thought of as "just a trigger")

<pre>
[InputPort(Name = "Activate", Description = "Test of a void input")]
public void OnActivateTriggered()
{
	CryConsole.LogAlways("The activate port was triggered.");
	ActivateOutput(voidOutput);
}
</pre>

**An integer input**

<pre>
[InputPort(Name = "Test Int", Description = "Test of an int input")]
public void OnIntTriggered(int value)
{
	CryConsole.LogAlways("The int port was triggered, value is {0}", value.ToString());
	ActivateOutput(testIntPortId, value);
}
</pre>

### Retrieving port values

In some situations, storing input values in managed memory is not a perfect solution because flowgraph inputs can be set to have default values. To solve this, we included Get...Value functions for each type.

<pre>
[InputPort(Name = "Activate", Description = "Firing a default or set value")]
public void OnActivateTriggered()
{
	CryConsole.LogAlways("The activate port was triggered.");
	ActivateOutput(integerOutput, GetIntValue(intInput));
}
</pre>

## Additional Info

At present, a maximum of 20 outputs and 20 inputs are supported due to C++ engine restrictions.