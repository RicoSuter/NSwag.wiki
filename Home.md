## Ways to use the toolchain

- [[Command Line|CommandLine]]
- [[T4 templates|T4]]
- [[NSwagStudio]]
- [[MSBuild]]
- [[Swagger and Swagger UI OWIN Middleware|OwinMiddleware]]
- [[Use OWIN Middleware in Global.asax|OwinGlobalAsax]]

## JSON Schema generator

- [XML Documentation](https://github.com/NJsonSchema/NJsonSchema/wiki/XML-Documentation) (NJsonSchema)
    - The `NSwag.AspNetCore` NuGet package automatically installs the required NuGet packages for reading XML Documentation. 
- [Enums](https://github.com/NJsonSchema/NJsonSchema/wiki/Enums) (NJsonSchema)
- [Inheritance](https://github.com/NJsonSchema/NJsonSchema/wiki/Inheritance) (NJsonSchema)
- [Type Mappers](https://github.com/NJsonSchema/NJsonSchema/wiki/Type-Mappers) (NJsonSchema)

## Classes

Package: **NSwag.Core**

- [[SwaggerService]]

Package: **NSwag.CodeGeneration**

- **Swagger Generators:**
    - [[WebApiToSwaggerGenerator]]: ASP.NET Web API to Swagger
        - [[Operation and Document Processors]]

- **Code Generators:**
    - [[SwaggerToTypeScriptClientGenerator]]: TypeScript Client
    - [[SwaggerToCSharpClientGenerator]]: CSharp Client
    - [[SwaggerToCSharpControllerGenerator]]: CSharp WebAPI Controllers (contract first/schema first development)

Package: **NSwag.AssemblyLoader**

- **Swagger Generators:**
    - [[WebApiAssemblyToSwaggerGenerator]]: ASP.NET Web API to Swagger
    - [[AssemblyTypeToSwaggerGenerator]]: Types from .NET assemblies