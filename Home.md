# Latest CryMono version
* Current Version: [[0.2.1|Release-notes-0.2.1]]
* Next Release: [[0.3|Release-notes-0.3]]

For detailed update information on earlier versions, see [[Release Notes]].

# Technical Documentation

* [[Integrating CryMono into an existing CryENGINE project]]

* [[CryMono Interface Generated Documentation|http://crymono.inkdev.net]]

# [[MonoScriptSystem & ScriptCompiler|MonoScriptSystem]]
The MonoScriptSystem (accessed via gEnv->pMonoScriptSystem) is the main module of the CryMono implementation and handles everything from Mono initialization to managed code invokes.

## Subsystems
MonoScriptSystem features a couple of subsystems intended to host functionality intended for specific CryENGINE systems, i.e. the EntitySystem. These subsystems communicate with C# using [[ScriptBinds]], static methods used to for example registering entities.

### [[EntitySystem]]
The EntitySystem handles registering entities and setting / getting vital entity data i.e. world position when invoked by managed code.

### [[FlowSystem]]
Shipped with CryMono 0.2, handles registering flow nodes and serves as a way for nodes to easily check whether ports are open etc.

### [[CryConsole]]
A multi-purpose class used for logging and handling of CVars / CCommands.

### [[GameRules]]