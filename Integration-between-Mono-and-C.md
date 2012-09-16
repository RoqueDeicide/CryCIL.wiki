
## Exposing C++ Functions
In order to expose C++ functions and variable to the scripts, it's necessary to implement a new class. The easiest way to do this is by deriving the IMonoScriptBind class which provides most of the functionalities.

**C++**

	class CScriptbind_Log : public IMonoScriptBind
	{
	public:
		CScriptbind_Log() { REGISTER_METHOD(Log); }
		~CScriptbind_Log() {}

	protected:
		// IMonoScriptBind
		virtual const char *GetNamespace() override { return "CryEngine.Native"; }
		virtual const char *GetClassName() { return "NativeLoggingMethods"; }
		// ~IMonoScriptBind

		static void Log(mono::string text) { CryLogAlways(ToCryString(text)); }
	};

**C#**

	using System;
	using System.Runtime.CompilerServices;
	
	namespace CryEngine.Native
	{
		class NativeLoggingMethods 
		{
			[MethodImplAttribute(MethodImplOptions.InternalCall)]
			extern internal static void _Log(string text);

			public void Log(string text)
			{
				_Log(text);
			}
		}
	}

Using the code above, the user can then call the C++ Log method as followed:
`NativeLoggingMethods.Log("myString");`