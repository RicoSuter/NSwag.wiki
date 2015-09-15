TODO: Introduction

## Client generators

Generate TypeScript client code from a Swagger specifiation, see [[SwaggerToCSharpGenerator]]:

    nswag typescript /input:MyWebService.swagger /output:MyClass.cs

Generate C# client code from a Swagger specifiation, see [[SwaggerToTypeScriptGenerator]]:

    nswag csharp /input:MyWebService.swagger /output:MyClass.cs /class:MyServiceClient /namespace:MyNamespace
