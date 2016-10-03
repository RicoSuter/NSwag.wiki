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

To generate the Swagger specification for a controller in a .NET Core assembly, follow these steps: 

1. Right-click your project and select "Publish..." to publish your project to the file system (publishes all necessary .dll to your file system).
2. In the NSwagStudio or the command line tools use the following settings: 
    - **AssemblyPath:** `MyApplication\bin\Release\PublishOutput\MyApplication.dll`
    - **Web.config:** `MyApplication\bin\Release\PublishOutput\web.config`
