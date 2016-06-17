**Package:** NSwag.AssemblyLoader

The `WebApiAssemblyToSwaggerGenerator` class generates a Swagger specification for a Web API controller which is loaded from an external .NET assembly: 
	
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

## Settings

More information: [WebApiAssemblyToSwaggerGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.AssemblyLoader/SwaggerGenerators/WebApi/WebApiAssemblyToSwaggerGeneratorSettings.cs)

## Load Web API controller from a .NET Core assembly (DNX)

**Loading .NET Core RC2 libraries is currently broken, see https://github.com/NSwag/NSwag/issues/110. Use the `NSwag.AspNetCore` middleware to server the Swagger spec and load it via URL.**

To generate the Swagger specification for a controller in a .NET Core assembly, follow these steps: 

1. Open the project projerties and enable `Produce outputs on build` in the "Build" tab
2. Compile your project so that the outputs are available
3. Right-click your project and select "Publish..." to publish your project to the file system.
4. In the NSwagStudio or the command line tools use the following settings: 
    - **ReferencePaths:** `MyApplication\Debug\PublishOutput\approot\packages`
    - **AssemblyPath:** `MyApplication\Debug\dnxcore50\MyApplication.dll`