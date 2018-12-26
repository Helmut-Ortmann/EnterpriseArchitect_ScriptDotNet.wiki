# Adapt EA VB Scripts

Create an EA Script to adapt it with a little glue code:

* Include !INC ScriptDotNet.RunCommandVb
* Glue ScriptCSharp.exe

The beauty is that EA uses templates and you have to fill in three lines or so.

## Include !INC ScriptDotNet.RunCommandVb

Just insert the line.

![Include !INC ScriptDotNet.RunCommandVb](images/VbScriptInclude.png)

## Glue ScriptCSharp.exe

![Glue Code](images/VbScriptGlueCode.png)

### Example

```vbscript
dim thePackage as EA.Package
set thePackage = Repository.GetTreeSelectedObject()
runCommand "%EA_SCRIPT_HOME%ScriptCSharp.exe", "TraversePackage", thePackage.PackageGUID
```

## Glossary

* VS Visual Studio 2017

## References

* [EA Script Group Properties](https://sparxsystems.com/enterprise_architect_user_guide/14.0/automation/scripts_tab.html)
