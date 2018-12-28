# Installation

## Installation

Here you find information to setup and use ScriptCSharp in an Visual Studio environment with your EA model. Other IDEs are working similare.

- Setup Visual 2017
- Setup EA
- Environment Variables
  - EA_SCRIPT_HOME Folder with all the C# *.dll, *.exe

## Deployment

### Scripts Folder

The place where the [Post-build](#post-build-event) event copies the *.exe and *.dll files and EA calls the C# Console Applications.

The *.exe to call from VB Script is then:

- %EA_SCRIPT_HOME%ScriptCSharp.exe or whatever the name is

### Environment Variable

The User Environment Variable **'EA_SCRIPT_HOME'** points to the Scripts Folder.

The script 'SetEnvProductive.bat' sets it to your productive environment.
The script 'SetEnvDebug.bat' sety it to your debug environment

Example:

- c:\myWorkEnvironemnt\MyEaScripts\

Remark:
You have to restart after a change of the Environment Variable value the involved Windows processes:

- EA

## Procedure


1. Install VS 2017
2. Clone 'EnterpriseArchitect_ScriptDotNet'
3. [Update References](#update-references)
4. Create your Script Library (e.g. c:\temp\EaScripts\)
5. [Update Post-build event](#post-build-event), release for Script installation in productive environment
   - Project Properties, Build Events, Edit Pre-build...
   - "$(SolutionDir)ScriptCSharp\Scripts\Install.bat" "$(SolutionDir)ScriptCSharp\bin\Release" "c:\temp\EaScripts"
6. Build for release
7. Adapt & run:  SetEnvProductive.bat to point to your VS bin\release folder
8. Open EA model ScriptDotNet.eap
9. Select a Package, Specialize, Scripts, TraversePackage

### Project ScriptCSharp

1. Project ScriptCSharp
2. References, Add References
3. Select, Edit
   - Interop.EA
   - SparxSystems.Repository
   - Path: your EA Installation
   - Properties:
     - Copy Local: true
     - Embed Interop Types: false
4. References, Add References, Assemblies, System.Windows.Forms

![Add References](images/InstallationReferences.png)
![Reference property](images/InstallationProperty.png)

### Project ScriptCSharpLinq

All of project ScriptCSharp and:

- References, Add References, Browse, 
  - ScriptCSharpLinq\Library\hoLinqToSql.dll
- Nuget packages
  - linq2db (2.6.1)
  - MoreLinq (useful extensions LINQ)

### Post-build event

The Post-build event copies the \bin\release\ to your Script 

![Post-build event](images/InstallationPostBuildEvent.png)

### Adapt & Run SetEnvProductive.bat

Adapt & run:

- SetEnvDebug.bat  (path: bin\debug of your environment)  
- SetEnvProductive.bat (path: bin\release of your environment)

### First try

![Run Script TraversePackage from Browser](images/TutorialTraversePackage.png)

## Glossary

- VS Visual Studio 2017

## References

- [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
