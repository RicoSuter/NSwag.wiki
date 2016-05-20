Package: **NSwag.MSBuild**

Install the NuGet package. Then you can use the variable `$(NSwagPath)` in your `.csproj` file: 

```xml
<Target Name="AfterBuild">
	<Exec Command="$(NSwagPath) webapi2swagger /assembly:$(OutDir)/MyWebAssembly.dll /controllers:MyNamespace.MyController /output:swagger.json" />
	<Exec Command="$(NSwagPath) swagger2tsclient /input:swagger.json /output:Scripts/MyController.ts" />
</Target>
```