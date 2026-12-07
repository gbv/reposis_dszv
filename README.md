# reposis_dszv

[MIR](https://github.com/MyCoRe-Org/mir) plugin with project-specific customizations
for the document server of the German Study Center in Venice (DSZV).

Compatible with **MIR 2025.06.x**.

## Installation

* Run `mvn clean install`.
* Copy the generated JAR to `~/.mycore/(dev-)mir/lib/`.
* Configure `mycore.properties` if necessary.

## Development

To enable hot reloading of XSL and frontend resources during development,
add the following properties to `mycore.properties`:

```properties
MCR.Developer.Resource.Override=/path/to/reposis_dszv/src/main/resources
MCR.LayoutService.LastModifiedCheckPeriod=0
MCR.UseXSLTemplateCache=false
MCR.SASS.DeveloperMode=true
```
