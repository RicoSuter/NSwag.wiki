- **Package:** NSwag.AssemblyLoader
- **Settings:** [WebApiAssemblyToSwaggerGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/WebApiAssemblyToSwaggerGeneratorSettings.cs)

The `WebApiAssemblyToSwaggerGenerator` class generates a Swagger specification for a Web API controller which is loaded from an external .NET assembly: 
	
```cs
var settings = new WebApiAssemblyToSwaggerGeneratorSettings
{
    AssemblyPath = "path/to/assembly.dll"
    DefaultUrlTemplate = "api/{controller}/{action}/{id}"
};

var generator = new WebApiAssemblyToSwaggerGenerator(settings);
var document = generator.GenerateForController("MyWebApiControllerName"); 

var swaggerJson = document.ToJson();
```

The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded. 

The generator uses the [[WebApiToSwaggerGenerator]] generator to produce the Swagger specification.

More information about the [[Assembly loading]].

# .NET Core

## Load Web API controllers from a .NET Core assembly

**Generating Swagger specifications for .NET Core via assembly reflection is still experimental. Some assemblies may not be loadable in a full .NET Framework host. We recommend to [use the NSwag .NET Core middlewares](https://github.com/NSwag/NSwag/wiki/Middlewares).**

**Important:** In order to make this work, NSwagStudio, NSwag.exe or the NSwag library host needs to run in x64 mode (check NSwagStudio window title or NSwag.exe header output). 

To generate the Swagger specification for a controller in a .NET Core assembly, follow these steps: 

1. Right-click your ASP.NET Core Web API project and select "Publish..." to publish your project to the file system (publishes all necessary .dll to your file system). 
2. Conigure NSwag (the Web API assembly input settings):  
    - **AssemblyPath:** `C:\Projects\MyApplication\bin\Debug\MyApplication.dll`
    - **ReferencePaths:** 
        - `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\1.0.0` 
            - Use the same .NET Core Framework version as your application
            - This directory contains the .NET Core system assemblies in the x64 (this is why the host must be running in x64 mode)
        - `C:\Projects\MyApplication\bin\Release\PublishOutput`
    - **ConfigurationPath (path to Web.config):** `C:\Projects\MyApplication\web.config`
    - Set `IsAspNetCore` setting to true

**Sample configuration in NSwagStudio for a .NET Core Web API assembly:**

![](WebApiAssemblyToSwaggerGenerator_ConfigNetCore.png)

**.NET Core 2.0**

Because a ASP.NET Core 2.0 is not published with all required DLLs, you have to add the following config to your .csproj: 

    <PublishWithAspNetCoreTargetManifest>false</PublishWithAspNetCoreTargetManifest>

This makes the compiler output all required DLLs to the output directory. If you want to fully publish only once, use: 

    dotnet publish --self-contained --runtime your_runtime