# Adapt EA VB Scripts

Create an EA Vb Script to adapt it with a little glue-code:

- Include: !INC ScriptDotNet.RunCommandVb
- Glue to your code: runCommand "%EA_SCRIPT_HOME%ScriptCSharp.exe", "TraversePackage",guid, ""

The beauty is that EA uses templates and you have to fill in three lines or so.

## Include !INC ScriptDotNet.RunCommandVb

Just insert the line.

![Include !INC ScriptDotNet.RunCommandVb](images/VbScriptInclude.png)

## Glue to ScriptCSharp.exe

![Glue Code](images/VbScriptGlueCode.png)

### Example

```vbscript
dim thePackage as EA.Package
set thePackage = Repository.GetTreeSelectedObject()
runCommand "%EA_SCRIPT_HOME%ScriptCSharp.exe", "TraversePackage", thePackage.PackageGUID, ""
```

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
- [WiKi](../../wiki)
