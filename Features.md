# Features

Features and Screenshots.

## Supported Languages

- C#
- [Java](Java)
- EA VB Script, see [EA Script Types](#EA Script-Types)

With the shown examples it should be easy to use other languages for your Scripting like VB, F#, C++,..

## Examples

### TraversePackage

Implemented for C# and [Java](Java).

#### Activate

![Run Script TraversePackage from Browser](images/TutorialTraversePackage.png)

#### Results

![Results Script](images/TutorialTraversePackageResult.png)

### ListDiagramElements

![ListDiagramElements](images/TutorialListDiagramElements.png)

### Model Search

Run a Script on a selected row of Search Results.

![Script Group Model Search](images/ScriptGroupModelSearch.png)

### Project Search

Adds a new Search to your EA project Search Window, Category "Scripts". The beauty is that you can implement Project Searches which aren't possible with SQL.

You can, e.g. use such Project Search Scripts in:

- Matrix to collect source and target items to visualise.

![Script Group Project Search](images/ScriptGroupProjectSearch.png)

## EA Script-Types

In the EA Script-Groups you create VB Scripts which later appear in Context Menues.

| Group                             | Description                                                                      | ContextMenu of                                |
| ---                               | ---                                                                              | -----                                         |
| Browser                           | Works from Browser Context                                                       | Browser                                       |
| Diagram                           | Works from Diagram Context                                                       | Diagram                                       |
| [ModelSearch](#Model-Search)      | Result row in Search Window, context of Project Search results                   | Selected rows in Search Window                |
| [ProjectSearch](#Project-Search)  | Search in Project, shows up in Category of EA Project Search Window (CTRL+F)     | Category in EA Project Search Window (CTRL+F) |
| Normal                            | A piece of code you can start                                                    | no                                            |

![Script Group and Browser Context](images/ScriptGroupContextMenu.png)
![ListDiagramElements](images/TutorialListDiagramElements.png)
![Script Group Project Search](images/ScriptGroupProjectSearch.png)
![Script Group Model Search](images/ScriptGroupModelSearch.png)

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
