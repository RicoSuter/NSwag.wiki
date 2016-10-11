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

# .NET Core

## Load Web API controllers from a .NET Core assembly

**Generating Swagger specifications for .NET Core via assembly reflection is still experimental. Some assemblies cannot be loaded in a full .NET Framework host. We recommend to [use the NSwag .NET Core middlewares](https://github.com/NSwag/NSwag/wiki/Middlewares).**

**Important:** In order to make this work, you need to run NSwagStudio or NSwag.exe in x64-mode (see NSwagStudio window title or NSwag.exe header)

To generate the Swagger specification for a controller in a .NET Core assembly, follow these steps: 

1. Right-click your project and select "Publish..." to publish your project to the file system (publishes all necessary .dll to your file system). 
2. Conigure NSwag (the Web API assembly input settings):  
    - **AssemblyPath:** `MyApplication\bin\Debug\MyApplication.dll`
    - **ReferencePaths:** 
        - `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\1.0.0` (use correct .NET Core FW version)
        - `MyApplication\bin\Release\PublishOutput`
    - **ConfigurationPath (path to Web.config):** `MyApplication\web.config`
    - Set `IsAspNetCore` setting to true

**Sample configuration in NSwagStudio for a .NET Core Web API:**

![](WebApiAssemblyToSwaggerGenerator_ConfigNetCore.png)