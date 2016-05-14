## Ways to use the toolchain

- [[CommandLine]]
- [[T4 templates|T4]]
- [[NSwagStudio]]

## Classes

##### Package: **NSwag.Core**

- [[SwaggerService]]

##### Package: **NSwag.CodeGeneration**

- **Swagger Generators:**
    - ASP.NET Web API to Swagger
        - [[WebApiToSwaggerGenerator]]

- **Code Generators:**
    - **TypeScript Client**
        - [[SwaggerToTypeScriptClientGenerator]]
    - **CSharp Client**
        - [[SwaggerToCSharpClientGenerator]]
    - **CSharp WebAPI Controllers** (contract first/schema first development)
        - [[SwaggerToCSharpControllerGenerator]]

##### Package: **NSwag.AssemblyLoader**

- **Swagger Generators:**
    - ASP.NET Web API to Swagger
        - [[WebApiAssemblyToSwaggerGenerator]]
    - Types from .NET assemblies
        - [[AssemblyTypeToSwaggerGenerator]]