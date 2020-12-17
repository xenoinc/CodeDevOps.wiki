## .NET Standard
Projects (`.csproj`) which use the .NET Standard should include the following flag to disable the auto-creation of the folder, `netstandard`. So now projects will be build in the folder specified and not, "the folder" + "\netstandard"

```xml
<PropertyGroup>
  <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
</PropertyGroup>
```
