# Parts

ScriptDotNet ships with the following parts:

## Projects

### ScriptCSharp

C# project to show how to implement scripting with C#.

- Console Application, ScriptCSharp.exe
- [Helper Scripts](#Scripts) (Install, Test, Set environemnt Variable)
- Library for dll's
- EA Repository ScriptDotNet.eap
- [EA VB Scripts as examples](#ea-vb-scripts)

#### Environment variable

- EA_SCRIPT_HOME
  - The directory of the C# Console Applications to handle your requests. 

#### Scripts

Scripts to help you. If you want to use them you have to adapt them to your environment.

| Name         | Function                              | Adapt |
|---           | ----                                  | ----  |
| CheckEnv.bat | Check environment if proper installed |  no   |
| Install.bat  | Installation of ScriptCSharp          |  no   |
| SetEnvDebug.bat | Set the EA_SCRIPT_HOME environment variable to the DEBUG script folder | Folder path debug (\debug\bin\) |
| SetEnvProductive.bat | Set the EA_SCRIPT_HOME environment variable to the productive script folder | Folder path productive (\release\bin\ or your installationfolder) |

#### EA VB Scripts

To give you a start:

| Name                 | Group   | Function                                           |
|---                   |---      |---                                                 |
| ListDiagramElements  | Diagram | Example to run a Script from the Diagram Context    |
| RunCommandVb         | Normal  | Script to include, calls ScriptCSharp.exe          |
| RunCommandVbTest     | Normal  | Test RunCommandVb and the call of ScriptCSharp.exe |
| Search               | Search  | Example to run a Script from the Search Context    |
| TraversePackage      | Browser | Example to run a Script from the Browser Context    |


## Glossary

- VS Visual Studio 2017

## References

- [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
