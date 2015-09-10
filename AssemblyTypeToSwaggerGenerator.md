Generates a Swagger definition file with the given type and no operations. The intention is to generate DTO classes for other programming platforms. 

    var swaggerJson = AssemblyTypeToSwaggerGenerator
        .FromAssemblyType("path/to/assembly.dll", "FullTypeName");