**Package:** NSwag.AssemblyLoader

The following code generates a Swagger specification for the given type and no operations. The intention is to generate DTO classes for other programming platforms from via a Swagger specification. 

```cs
var settings = new AssemblyTypeToSwaggerGenerator
{
	AssemblyPath = "path/to/assembly.dll"
};

var generator = new AssemblyTypeToSwaggerGenerator(settings);
var document = generator.Generate(new string[] { "FullTypeName" });

var swaggerSpecification = document.ToJson();
```

The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded.

## Settings

More information: [AssemblyTypeToSwaggerGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.AssemblyLoader/SwaggerGenerators/AssemblyTypeToSwaggerGeneratorSettings.cs)