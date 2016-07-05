## Ways to use the toolchain

- [[Command Line|CommandLine]]
- [[T4 templates|T4]]
- [[NSwagStudio]]
- [[MSBuild]]
- [[Swagger and Swagger UI OWIN Middleware|OwinMiddleware]]

## Topics 

- [Inheritance](https://github.com/NJsonSchema/NJsonSchema/wiki/Inheritance) (NJsonSchema)
- [Enums](https://github.com/NJsonSchema/NJsonSchema/wiki/Enums) (NJsonSchema)
- [XML Documentation](https://github.com/NJsonSchema/NJsonSchema/wiki/XML-Documentation) (NJsonSchema)
    - The `NSwag.AspNetCore` NuGet package automatically installs the required NuGet packages for reading XML Documentation. 

## Classes

Package: **NSwag.Core**

- [[SwaggerService]]

Package: **NSwag.CodeGeneration**

- **Swagger Generators:**
    - [[WebApiToSwaggerGenerator]]: ASP.NET Web API to Swagger

- **Code Generators:**
    - [[SwaggerToTypeScriptClientGenerator]]: TypeScript Client
    - [[SwaggerToCSharpClientGenerator]]: CSharp Client
    - [[SwaggerToCSharpControllerGenerator]]: CSharp WebAPI Controllers (contract first/schema first development)

Package: **NSwag.AssemblyLoader**

- **Swagger Generators:**
    - [[WebApiAssemblyToSwaggerGenerator]]: ASP.NET Web API to Swagger
    - [[AssemblyTypeToSwaggerGenerator]]: Types from .NET assemblies