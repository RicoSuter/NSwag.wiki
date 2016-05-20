Package: **NSwag.MSBuild**

After installing the `NSwag.MSBuild` NuGet package, you can use the variable `$(NSwagPath)` in your `.csproj` file to run the NSwag command line tool in an MSBuild target: 

```xml
<Target Name="AfterBuild">
	<Exec Command="$(NSwagPath) webapi2swagger /assembly:$(OutDir)/MyWebAssembly.dll /controllers:MyNamespace.MyController /output:swagger.json" />
	<Exec Command="$(NSwagPath) swagger2tsclient /input:swagger.json /output:Scripts/MyController.ts" />
</Target>
```

(Experimental)