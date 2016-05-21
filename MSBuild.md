Package: **NSwag.MSBuild**

After installing the `NSwag.MSBuild` NuGet package into your project, you can use the variable `$(NSwagPath)` in your `.csproj` file to run the NSwag command line tool in an MSBuild target. This way the tools can easily be updated via NuGet. 

```xml
<Target Name="AfterBuild">
	<Exec Command="$(NSwagExe) webapi2swagger /assembly:$(OutDir)/MyWebAssembly.dll /controllers:MyNamespace.MyController /output:swagger.json" />
	<Exec Command="$(NSwagExe) swagger2tsclient /input:swagger.json /output:Scripts/MyController.ts" />
</Target>
```

See [[Command Line|CommandLine]] for more information.