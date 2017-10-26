[[Roadmap]] | [[SDK Development|SDK Development]] | [[Contribute]]

## Ways to use the toolchain

- [[Command Line|CommandLine]] (via NPM or MSI Installer)
- [[NSwagStudio]] (Windows GUI)
    - Edit [[.nswag configuration files|NSwag Configuration Document]] which can be executed via command line 
    - Swagger specification via URL or from a .NET assembly (no running web app needed)
- ASP.NET HTTP Middlewares
    - [[Swagger and Swagger UI OWIN and ASP.NET Core Middlewares|Middlewares]]
    - [[How to use the OWIN Middlewares in Global.asax|OwinGlobalAsax]]
    - [[Enable full exception serialization (JsonExceptionFilterAttribute)|JsonExceptionFilterAttribute]]
- Run as part of the [[MSBuild]] process
- [[T4 templates|T4]]

## Tutorials

- [Video Tutorial: How to integrate NSwag into your ASP.NET Core Web API project (5 mins)](https://www.youtube.com/watch?v=lF9ZZ8p2Ciw)
- [Integrate the NSwag toolchain into your ASP.NET Web API project](https://blog.rsuter.com/nswag-tutorial-integrate-the-nswag-toolchain-into-your-asp-net-web-api-project/)
- [Generate an Angular 2 TypeScript client from an existing ASP.NET Web API web assembly](https://blog.rsuter.com/nswag-tutorial-generate-an-angular-2-typescript-client-from-an-existing-asp-net-web-api-web-assembly/)

## Specification

- [[SwaggerDocument]] class: The .NET class describing a Swagger specification

## Swagger Generation

**Available Swagger generators:**

- [[WebApiToSwaggerGenerator]]: Generate a Swagger specification from Web API controller classes
- [[WebApiAssemblyToSwaggerGenerator]]: Generate a Swagger specification from a Web API assembly
    - [[Assembly loading]]

**Customizations and extension points:**

You can customize the Swagger generator with the following extension points of NSwag: 

- [[Document Processors and Operation Processors]]

The Swagger generators use the JSON Schema generator from the [NJsonSchema](http://njsonschema.org) project: 

- [JsonSchemaGenerator](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGenerator) (NJsonSchema): Generates schemas from .NET classes
- [XML Documentation](https://github.com/NJsonSchema/NJsonSchema/wiki/XML-Documentation) (NJsonSchema)
    - The `NSwag.AspNetCore` NuGet package automatically installs the required NuGet packages for reading XML Documentation. 
- [Enums](https://github.com/NJsonSchema/NJsonSchema/wiki/Enums) (NJsonSchema)
- [Inheritance](https://github.com/NJsonSchema/NJsonSchema/wiki/Inheritance) (NJsonSchema): How to describe and generate inheritance of DTO classes.
- [Type Mappers](https://github.com/NJsonSchema/NJsonSchema/wiki/Type-Mappers) (NJsonSchema): Type mappers allow you to generate a custom JSON Schema for a given .NET type. 
- [Schema Processors](https://github.com/RSuter/NJsonSchema/wiki/Schema-Processors) (NJsonSchema): Post process the generation of the schema or child schemas

## Code Generation

- [Templates](https://github.com/RSuter/NJsonSchema/wiki/Templates) (NJsonSchema)
    - [TypeScript Client templates](https://github.com/RSuter/NSwag/tree/master/src/NSwag.CodeGeneration.TypeScript/Templates/Liquid)
    - [TypeScript templates](https://github.com/RSuter/NJsonSchema/tree/master/src/NJsonSchema.CodeGeneration.TypeScript/Templates/Liquid) (NJsonSchema)
    - [CSharp Client templates](https://github.com/RSuter/NSwag/tree/master/src/NSwag.CodeGeneration.CSharp/Templates/Liquid)
    - [CSharp templates](https://github.com/RSuter/NJsonSchema/tree/master/src/NJsonSchema.CodeGeneration.CSharp/Templates/Liquid) (NJsonSchema)


**Available code generators:**

- [[SwaggerToTypeScriptClientGenerator]]: Generate TypeScript clients
- [[SwaggerToCSharpClientGenerator]]: Generate CSharp clients
- [[SwaggerToCSharpControllerGenerator]]: Generate CSharp Web API controllers (contract first/schema first development)

**Extension points:**

- [[Property Name Generators]]: Customize the generation of property names. 
- [Schema Name Generators](https://github.com/RSuter/NJsonSchema/wiki/Schema-Name-Generators) (NJsonSchema): Customize the names of schema 'definitions' keys.
- [Type Name Generators](https://github.com/NJsonSchema/NJsonSchema/wiki/Type-Name-Generators) (NJsonSchema): Customize the way how C#/TypeScript class or interface names are generated.
