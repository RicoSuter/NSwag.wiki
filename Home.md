## Ways to use the toolchain

- [[Command Line|CommandLine]]
- [[NSwagStudio]]
    - Swagger specification via URL or from a .NET assembly (no running web app needed)
- ASP.NET HTTP Middlewares
    - [[Swagger and Swagger UI OWIN and ASP.NET Core Middlewares|Middlewares]]
    - [[How to use the OWIN Middlewares in Global.asax|OwinGlobalAsax]]
    - [[Enable full exception serialization|JsonExceptionFilterAttribute]]
- [[MSBuild]]
- [[T4 templates|T4]]

## Tutorials

- [Integrate the NSwag toolchain into your ASP.NET Web API project](https://blog.rsuter.com/nswag-tutorial-integrate-the-nswag-toolchain-into-your-asp-net-web-api-project/)
- [Generate an Angular 2 TypeScript client from an existing ASP.NET Web API web assembly](https://blog.rsuter.com/nswag-tutorial-generate-an-angular-2-typescript-client-from-an-existing-asp-net-web-api-web-assembly/)

## JSON Schema generator

The NSwag Swagger generator uses the JSON Schema generator from the [NJsonSchema](http://njsonschema.org) project. 

- [JsonSchemaGenerator](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGenerator) (NJsonSchema): Generates schemas from .NET classes
- [XML Documentation](https://github.com/NJsonSchema/NJsonSchema/wiki/XML-Documentation) (NJsonSchema)
    - The `NSwag.AspNetCore` NuGet package automatically installs the required NuGet packages for reading XML Documentation. 
- [Enums](https://github.com/NJsonSchema/NJsonSchema/wiki/Enums) (NJsonSchema)
- [Inheritance](https://github.com/NJsonSchema/NJsonSchema/wiki/Inheritance) (NJsonSchema): Add custom properties to the generated JSON objects (e.g. "x-documentation-link").
- [Type Mappers](https://github.com/NJsonSchema/NJsonSchema/wiki/Type-Mappers) (NJsonSchema): Type mappers allow you to generate a custom JSON Schema for a given .NET type. 

## Code generators

- [Type Name Generators](https://github.com/NJsonSchema/NJsonSchema/wiki/Type-Name-Generators)

## Classes

Package: **NSwag.Core**

- [[SwaggerDocument]]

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