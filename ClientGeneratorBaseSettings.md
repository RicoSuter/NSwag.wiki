- **Package:** NSwag.CodeGeneration
- **Class:** [ClientGeneratorBaseSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/ClientGeneratorBaseSettings.cs)

Common settings for all client code generators. 

**Properties**

- **ClassName**
- **OperationGenerationMode:** Defines how to generate operations based on the given operation IDs
    - `MultipleClientsFromOperationId` (default): Multiple clients from the Swagger operation ID in the form `{controller}_{action}`.
    - `MultipleClientsFromPathSegments`: From path segments (operation name = last segment, client name = second to last segment).
    - `SingleClientFromOperationId`: From the Swagger operation ID.
- **GenerateDtoTypes**
- **GenerateClientInterfaces**
- **GenerateClientClasses**

**Base settings for:** 

- [[SwaggerToTypeScriptClientGeneratorSettings]] 
- [[SwaggerToCSharpGeneratorSettings]]
    - [[SwaggerToCSharpClientGeneratorSettings]]
    - [[SwaggerToCSharpControllerGeneratorSettings]]