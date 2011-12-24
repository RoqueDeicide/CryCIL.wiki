# Latest CryMono version
* Current Version: [[0.1|Release-notes-0.1]]
* Next Release: [[0.2|Release-notes-0.2]]

# Technical Documentation

* [[Integrating CryMono into an existing CryENGINE project]]

# [[MonoScriptSystem]]
The MonoScriptSystem (accessed via gEnv->pMonoScriptSystem) is the main module of the CryMono implementation and handles everything from Mono initialization to C# script invokes.

## Subsystems
MonoScriptSystem features a couple of subsystems intended to host functionality intended for specific CryENGINE systems, i.e. the EntitySystem. These subsystems communicate with C# using [[ScriptBinds]], static methods used to for example registering entities.

### [[EntitySystem]]

### [[FlowSystem]]

### [[CryConsole]]

### [[GameRules]]