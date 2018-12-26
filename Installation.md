# Installation

Here you find information to setup and use ScriptCSharp in an Visual Studio environment with your EA model. Other IDEs are working similare.

- Setup Visual 2017
- Setup EA

## Procedure

1. Install VS 2017
2. Clone 'EnterpriseArchitect_ScriptDotNet'
3. Update References
4. Update Build event release for Script installation in productive environment
   - Project Properties, Build Events, Edit Pre-build...
   - "$(SolutionDir)ScriptCSharp\Scripts\Install.bat" "$(SolutionDir)ScriptCSharp\bin\Release" "c:\temp\EaScripts"

![Post-build event](images/InstallationPostBuildEvent.png)

## Glossary

- VS Visual Studio 2017

## References

- [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
