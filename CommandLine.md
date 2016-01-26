To see all available command line commands and parameters, start the command line application **"NSwag.exe"** without parameters and enter "help" as command. All "input" parameter accept file paths, URLs and JSON data. 

## Swagger Generators

Generate Swagger specification from a Web API controller in a .NET assembly, see [[WebApiToSwaggerGenerator]]:

    nswag webapi2swagger /assembly:MyWebApiAssembly.dll 
                         /controller:MyNamespace.MyController 
                         /output:MyWebService.json

To generate a single Swagger specification for all controllers in the assembly, just call the command without the `controller` parameter:

    nswag webapi2swagger /assembly:MyWebApiAssembly.dll 
                         /output:MyWebService.json

## Client Generators

Generate TypeScript client code from a Swagger specifiation, see [[SwaggerToTypeScriptClientGenerator]]:

    nswag swagger2typescript /input:MyWebService.json 
                             /output:MyModule.ts

Generate C# client code from a Swagger specifiation, see [[SwaggerToCSharpClientGenerator]]:

    nswag swagger2csharp /input:MyWebService.json 
                         /classname:MyServiceClient 
                         /namespace:MyNamespace
                         /output:MyServiceClient.cs

## JSON Schema converters

Generate C# classes from a JSON Schema: 

    nswag jsonschema2csharp /input:JsonSchema.json 
                            /output:MyClasses.cs

Generate TypeScript interfaces from a JSON Schema: 

    nswag jsonschema2typescript /input:JsonSchema.json 
                                /output:MyInterfaces.ts
