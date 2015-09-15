The following code generates a Swagger definition file with the given type and no operations. The intention is to generate DTO classes for other programming platforms. 

    var generator = new AssemblyToSwaggerGenerator("path/to/assembly.dll");
    var service = generator.FromAssemblyType("FullTypeName");
    
    var swaggerSpecification = service.ToJson();
    
The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded.