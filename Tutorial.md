# Tutorial

This tutorial shows you:

- How C# Scripts called from EA VB Scripts are working
- How to develop your own C# scripts
- The knowledge to use other languages like Java, VB, F#, C++

 This tutorial assumes you are using Visual Studio 2017. You may use other IDEs. For Java see [Java](Java).

## Installation

See [Installation](Installation)

### Quick start

- Unzip EaScripts.zip to your Script folder (eg. c:\\&lt;myProductive>\\&lt;MyEaScriptFolder>\)
- Set User Environment Variable
  - EA_SCRIPT_HOME=c:\\&lt;myProductive>\\&lt;MyEaScriptFolder>\
- Start EA Repository: ScriptDotNet.eap
- [Launch Script](#Launch)  

## EA

The repository we work with:

- ScriptDotNet.eap

## DEBUG

You can [debug](#debug-session) your code with VS / your IDE. You have to:

- Build in DEBUG mode
- Launch a Script, see [Launch](#Launch)
- After the Script reaches the Debug Dialog Box
  - Attach VS to ScriptDotNet.eap
  - Debug

### Prerequisites

- Ensure Project Debug Properties:
  - Start external program
    - C:\Program Files (x86)\Sparx Systems\EA\EA.exe
- Environment Variable 'EA_SCRIPT_HOME' set to the debug\bin folder
  - SETX EA_SCRIPT_HOME c:\MyVsSolutionPath\ScriptCSharp\bin\Debug\
  - Adapt and run ScriptCSharp\Scripts\SetEnvDebug.bat
  - Restart Visual Studio
- EA: Script Windows
  - Specialize, Scripting
- EA: Output Windows
  - Portals, Windows, System Output or
  - Find Command 'Output'

#### EA Debug settings

![Debug Settings](images/TutorialDebugSettings.png)

#### EA Script Windows

![VB Scripts](images/VbScriptsOverview.png)
  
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

#### Attach VS 2017 to ScriptCSharp.exe

![Attach to Process](images/TutorialAttachToProcess.png)

#### Launch

This description uses the delivered ScriptDotNet.eap Repository.

##### VB Script

- Include ScriptCSharp
  - !INC ScriptDotNet.RunCommandVb ' to include ScriptCSharp
- Call CSharp
  - runCommand "%EA_SCRIPT_HOME%ScriptCSharp.exe", "ListDiagramElements", currentDiagram.DiagramGUID ' Call
  - runCommand "%EA_SCRIPT_HOME%ScriptCSharp.exe", "TraversePackage", thePackage.PackageGUID         ' Call
  - runCommand "%EA_SCRIPT_HOME%ScriptCSharp.exe", "ModelSearch" ' Call, everything is done in C#, contect item contains the row in ModelSearch

##### Launch from Project Browser

![Run Script TraversePackage from Browser](images/TutorialTraversePackage.png)
![Results Script](images/TutorialTraversePackageResult.png)

## Launch from Diagram

![ListDiagramElements](images/TutorialListDiagramElements.png)

## Glossary

- VS Visual Studio 2017

## References

- [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
- [EA Community](https://community.sparxsystems.com/community-resources/1065-use-c-java-for-your-vb-script), Use C#, VB, F#, Java for your VB Scripting
- [Metrics](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Metric)
- [SPARX Webinar Hybrid Scripting](http://www.sparxsystems.com/resources/webinar/release/ea13/videos/hybrid-scripting.html)
- [SPARX Tutorial Hybrid Scripting](http://www.sparxsystems.com/resources/user-guides/automation/hybrid-scripting.pdf)
- [Where is the exe?](https://stackoverflow.com/questions/304319/is-there-an-equivalent-of-which-on-the-windows-command-line)
- [Why LINQ beats SQL](https://www.linqpad.net/WhyLINQBeatsSQL.aspx)
