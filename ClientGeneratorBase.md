Base class of: 

- [[SwaggerToCSharpClientGenerator]]
- [[SwaggerToTypeScriptClientGenerator]]

## Settings 

- **GenerateClientClasses**
- **GenerateClientInterfaces**
- **GenerateDtoTypes**
- **OperationGenerationMode:** 
        - **MultipleClientsFromOperationId** (default): Multiple clients from the Swagger operation ID in the form '{controller}_{action}'
	- **SingleClientFromOperationId:** The method names in the client class are generated from the given Swagger operation ID
	- **MultipleClientsFromPathSegments:** Multiple client classes are generated. The method names in the client classes from path segments (operation name = nth segment, client name = nth - 1 segment). 

If a Swagger specification contains multiple controllers, you should choose **MultipleClientsFromPathSegments** to generate one client class per controller. 

More information: [CodeGeneratorBaseSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/CodeGeneratorBaseSettings.cs)