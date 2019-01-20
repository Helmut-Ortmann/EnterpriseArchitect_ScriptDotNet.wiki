# Installation

Here you find information to setup and use C# (Projects: [ScriptCSharp](../tree/master/ScriptCSharp), [ScriptCSharpLinq](../tree/master/ScriptCSharpLinq)) in an Visual Studio environment with your EA model. Other IDEs or languages are working similare.

- Setup Visual 2017
- Setup EA or use the delivered EA model
- Environment Variables
  - **EA_SCRIPT_HOME** Folder with all the C# *.dll, *.exe

For [Java](Java) follow the instructions in [Java](Java).

## Procedure

1. Install VS 2017
2. Clone 'EnterpriseArchitect_ScriptDotNet'
3. [Update References](#References-Project-ScriptCSharp)
4. Create your Script Library (e.g. c:\temp\EaScripts\)
5. [Update Post-build event](#post-build-event), release for Script installation in productive environment
   - Project Properties, Build Events, Edit Pre-build...
   - "$(SolutionDir)ScriptCSharp\Scripts\Install.bat" "$(SolutionDir)ScriptCSharp\bin\Release" "c:\temp\EaScripts"
6. Build for release
7. Adapt & run:  SetEnvProductive.bat to point to your VS bin\release folder
8. Open EA model ScriptDotNet.eap
9. Select a Package, Specialize, Scripts, TraversePackage

### References Project ScriptCSharp

1. [Project ScriptCSharp](../tree/master/ScriptCSharp)
2. References, Add References
3. Select/Browse
   - Browse
     - Interop.EA
     - SparxSystems.Repository
     - Path: your EA Installation
     - Properties:
       - Copy Local: true
       - Embed Interop Types: false
   - Assemblies: 
4. References, Add References, Assemblies,
   - System.Windows.Forms
   - System.Speech

#### Browse References

![Add References](images/InstallationReferences.png)

#### Reference properties

![Reference property](images/InstallationProperty.png)

### References Project ScriptCSharpLinq

All of [Project ScriptCSharpLinq](../tree/master/ScriptCSharpLinq) and:

- References, Add References, Browse,..
  - ScriptCSharpLinq\Library\hoLinqToSql.dll
- Nuget packages
  - linq2db (2.6.1)
  - MoreLinq (useful extensions LINQ)

## Post-build event

The Post-build event copies the \bin\release\ to your Script

![Post-build event](images/InstallationPostBuildEvent.png)

## Adapt & Run SetEnvProductive.bat

Adapt & run:

- SetEnvDebug.bat  (path: bin\debug of your environment)  
- SetEnvProductive.bat (path: bin\release of your environment)

## First try

![Run Script TraversePackage from Browser](images/TutorialTraversePackage.png)

## EA Script-Types

In the EA Script-Groups you create VB Scripts which later appear in Context Menues.

| Group           | Description                                                  | Context Menu of                    |
| ---             | ---                                                          | -----                             |
| Browser         | Works from Browser                                           | Browser                           |
| Diagram         | Works from Diagram                                           | Diagram                           |
| ModelSearch     | Result row in Search Window                                  | Selected rows in Search Window    |
| Normal          | Runs the Script, no context                                  | no                                |
| Project Search  | Should be a Search, entry 'Script' in Category Search Window | no                                |

![Script Group and Browser Context](images/ScriptGroupContextMenu.png)
![Script Group Project Search](images/ScriptGroupProjectSearch.png)
![Script Group Model Search](images/ScriptGroupModelSearch.png)

## Import/Export EA Scripts

- Configure
  - Transfer
    - Export Referenced Data
    - Import Referenced Data  

![Export Referenced Data](images/ExportReferencedData.png)

## Deployment

### Scripts Folder

The place where the [Post-build](#post-build-event) event copies the *.exe and *.dll files and EA calls the C# Console Applications.

The *.exe to call from VB Script is then:

- **%EA_SCRIPT_HOME%ScriptCSharp.exe** or whatever the name is

### Environment Variable

The User Environment Variable **'EA_SCRIPT_HOME'** points to the Scripts Folder.

The script 'SetEnvProductive.bat' sets it to your productive environment.
The script 'SetEnvDebug.bat' sets it to your debug environment

Example:

- c:\myWorkEnvironemnt\MyEaScripts\

Remark:
You have to restart after a change of the Environment Variable value the involved Windows processes:

- EA

## What helps me

- Restart EA, VisualStduio, .., because changes to Environment Variable takes effect after stert of the *.exe,..
- [Where](https://stackoverflow.com/questions/304319/is-there-an-equivalent-of-which-on-the-windows-command-line) javac.exe from the comant line

## Glossary

- VS Visual Studio 2017

## References

- [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
- [EA Community](https://community.sparxsystems.com/community-resources/1065-use-c-java-for-your-vb-script), Use C#, VB, F#, Java for your VB Scripting
- [Metrics](https://github.com/Helmut-Ortmann/EnterpriseArchitect_hoTools/wiki/Metric)
- [Python](Python)
- [SPARX Webinar Hybrid Scripting](http://www.sparxsystems.com/resources/webinar/release/ea13/videos/hybrid-scripting.html)
- [SPARX Tutorial Hybrid Scripting](http://www.sparxsystems.com/resources/user-guides/automation/hybrid-scripting.pdf)
- [Where is the exe?](https://stackoverflow.com/questions/304319/is-there-an-equivalent-of-which-on-the-windows-command-line)
- [Why LINQ beats SQL](https://www.linqpad.net/WhyLINQBeatsSQL.aspx)
