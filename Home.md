## Ways to use the toolchain

- [[CommandLine]]
- [[T4 templates|T4]]
- [[NSwagStudio]]

## Classes

Package: **NSwag.Core**

- [[SwaggerService]]

Package: **NSwag.CodeGeneration**

Swagger Generators:

- [[WebApiToSwaggerGenerator]]: ASP.NET Web API to Swagger

Code Generators:

- [[SwaggerToTypeScriptClientGenerator]]: TypeScript Client
- [[SwaggerToCSharpClientGenerator]]: CSharp Client
- [[SwaggerToCSharpControllerGenerator]]: CSharp WebAPI Controllers (contract first/schema first development)

Package: **NSwag.AssemblyLoader**

- **Swagger Generators:**
    - ASP.NET Web API to Swagger
        - [[WebApiAssemblyToSwaggerGenerator]]
    - Types from .NET assemblies
        - [[AssemblyTypeToSwaggerGenerator]]