To see all available command line commands and parameters, start "NSwag.exe" without parameters and enter "help" as command.

## Swagger Generators

Generate Swagger specification from a Web API controller in a .NET assembly, see [[WebApiToSwaggerGenerator]]:

    nswag webapi /assembly:MyWebApiAssembly.dll /controller:MyNamespace.MyController /output:MyWebService.swagger

## Client Generators

Generate TypeScript client code from a Swagger specifiation, see [[SwaggerToCSharpGenerator]]:

    nswag typescript /input:MyWebService.swagger /output:MyClass.cs

Generate C# client code from a Swagger specifiation, see [[SwaggerToTypeScriptGenerator]]:

    nswag csharp /input:MyWebService.swagger /output:MyClass.cs /class:MyServiceClient /namespace:MyNamespace
