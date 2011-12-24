# Integrating CryMono into an existing CryENGINE project
This article is under construction.

## Supported CryENGINE titles
CryMono is developed using the latest version of the CryENGINE3 Free SDK, but should work on most CryENGINE titles shipping with C++ source code without any significant issues.

## Modifying CryGame to make use of CryMono

### GameStartup.h

* Add:

`#include <IMonoScriptSystem.h>`

* Add within CGameStartup:

`static bool InitCryMono();`

`static IMonoPtr m_pCryMono;`

### GameStartup.cpp

* Add: 

`#include <CryExtension/CryCreateClassInstance.h> `

`IMonoPtr CGameStartup::m_pCryMono;`

* Add to the top of the CGameStartup destructor:

`if(m_pCryMono)
	m_pCryMono->Release();`

* Add before REGISTER_COMMAND("g_loadMod", RequestLoadMod, VF_NULL, ""); in CGameStartup::Init:

`InitCryMono();`

* Add before LOADING_DONE; in CGameStartup::Init:

`m_pCryMono->PostInit();`

* Add after returnCode = m_pMod->Update(haveFocus, updateFlags); in CGameStartup::Update:

`if(gEnv->pMonoScriptSystem)
	gEnv->pMonoScriptSystem->Update();`

* Add:

`bool CGameStartup::InitCryMono()
{
	bool result = false;

	HINSTANCE cryMonoDll = CryLoadLibrary("CryMono.dll");
	
	IMonoScriptSystem::TEntryFunction InitMonoFunc = (IMonoScriptSystem::TEntryFunction)CryGetProcAddress(cryMonoDll, "InitCryMono");
	if (!InitMonoFunc)
	{
		CryFatalError("Specified CryMono DLL is not valid!");
		return false;
	}

	InitMonoFunc(gEnv->pSystem);
	if (!CryCreateClassInstance("CryMono", m_pCryMono))
	{
		CryFatalError("Failed to intialize CryMono");
		return false;
	}

	if (m_pCryMono)
	{
		CryLog("Initializing Mono Script System");
		m_pCryMono->Init();
	}

	return true;
}`