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

**Important: Because the settings have to be serialized and passed to the AppDomain/AssemblyLoadContext you cannot use setting properties with custom type extensions (TypeMappers, SchemaNameGenerator, TypeNameGenerator, etc.)**

More information about the [[Assembly loading]].

This class is used by NSwagStudio and NSwag.exe (command line tool, NPM, NSwag.MSBuild) to load assemblies and generate Swagger specs. 