The following code generates a Swagger specification for the given type and no operations. The intention is to generate DTO classes for other programming platforms from this specification. 

    var generator = new AssemblyTypeToSwaggerGenerator("path/to/assembly.dll");
    var service = generator.Generate("FullTypeName");
    
    var swaggerSpecification = service.ToJson();
    
The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded.