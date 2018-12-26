# Tutorial

This tutorial shows you how it works in a Visual Studio 2017 environment.

## Installation

### VS

- Project: ScriptCSharp
  - References (with copy to target)
    - Interop.EA
    - SparxSystems.Repository.dll

## EA

The repository we work with:

- ScriptDotNet.eap

## DEBUG

You can debug your code with VS / your IDE. You have to:

- Build in DEBUG mode
- After ScriptDotNet.eap reaches Debug Dialog Box
  - Attach VS to ScriptDotNet.eap
  - Debug

### Prerequisites

- Ensure Project Debug Properties:
  - Start external program
    - C:\Program Files (x86)\Sparx Systems\EA\EA.exe 
- Environment Variable 'EA_SCRIPT_HOME' set to the debug\bin folder
  - SETX EA_SCRIPT_HOME c:\hoData\Development\GitHub\EnterpriseArchitect_ScriptDotNet\ScriptCSharp\bin\Debug\
  - Adapt and run ScriptCSharp\Scripts\SetEnvDebug.bat
  - Restart Visual Studio
- EA: Script Windows
  - Specialize, Scripting
- EA: Output Windows
  - Portals, Windows, System Output or
  - Find Command 'Output'

![Debug Settings](images/TutorialDebugSettings.png)
  
### DEBUG Session

- You: Build solution in DEBUG mode
- You: Restart Visual Studio
- You: Set breakpoints
- You: Run Debug mode
- VS: Opens EA
- You: Open EA Repository 'ScriptDotNet.eap'
- You: EA: Browser, Specialize, Traverse Package
- EA:  Follow instruction
  - VS Attach to Process 'ScriptCSharp.exe'

![Attach to Process](images/TutorialAttachToProcess.png)
![Run Script TraversePackage from Browser](images/TutorialTraversePackage.png)
![Results Script](images/TutorialTraversePackageResult.png)

## Examples

![ListDiagramElements](images/TutorialListDiagramElements.png)

## Glossary

- VS Visual Studio 2017

## References

- [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
