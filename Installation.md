# Installation

Here you find information to setup and use ScriptCSharp in an Visual Studio environment with your EA model. Other IDEs are working similare.

- Setup Visual 2017
- Setup EA

## Procedure

1. Install VS 2017
2. Clone 'EnterpriseArchitect_ScriptDotNet'
3. [Update References](#update-reference)
4. Create your Script Library (e.g. c:\temp\EaScripts\)
5. [Update Post-build event](#post-build-event), release for Script installation in productive environment
   - Project Properties, Build Events, Edit Pre-build...
   - "$(SolutionDir)ScriptCSharp\Scripts\Install.bat" "$(SolutionDir)ScriptCSharp\bin\Release" "c:\temp\EaScripts"
6. Build for release
7. Adapt & run:  SetEnvProductive.bat to point to your VS bin\release folder
8. Open EA model ScriptDotNet.eap
9. Select a Package, Specialize, Scripts, TraversePackage

### Update References

1. Project ScriptCSharp
2. References, Add References
3. Select, Edit
   - Interop.EA
   - SparxSystems.Repository
   - Path: your EA Installation
   - Properties:
     - Copy Local: true
     - Embed Interop Types: False

![Add References](images/InstallationReferences.png)
![Reference property](images/InstallationProperty.png)

### Post-build event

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
