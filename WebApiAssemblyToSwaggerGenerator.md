**Package:** NSwag.AssemblyLoader

The following code generates a Swagger specification for a Web API controller class in an external .NET assembly: 
	
```cs
var settings = new WebApiAssemblyToSwaggerGeneratorSettings
{
    AssemblyPath = "path/to/assembly.dll"
    DefaultUrlTemplate = "api/{controller}/{action}/{id}"
};

var generator = new WebApiAssemblyToSwaggerGenerator(settings);
var swaggerService = generator.GenerateForController("MyWebApiControllerName"); 

var swaggerJson = swaggerService.ToJson();
```

The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded. 

The generator uses the [[WebApiToSwaggerGenerator]] generator to produce the Swagger specification.

Also check out the page [[T4]] which describes how to generate client code with Visual Studio T4 templates. 

## Settings

More information: [WebApiAssemblyToSwaggerGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.AssemblyLoader/SwaggerGenerators/WebApi/WebApiAssemblyToSwaggerGeneratorSettings.cs)

## Load Web API controller from a .NET Core assembly (DNX)

To generate the Swagger specification from a .NET Core assembly just follow these steps: 

1. Open project projerties and enable `Produce outputs on build` in the "Build" tab
2. Compile your project so that the outputs are available
3. Right-click your project and select "Publish..." and publish your project to the file system.
4. In the NSwag Studio or the command line tools use the following settings: 
    - **ReferencePaths:** `MyApplication\Debug\PublishOutput\approot\packages`
    - **AssemblyPath:** `MyApplication\Debug\dnxcore50\MyApplication.dll`