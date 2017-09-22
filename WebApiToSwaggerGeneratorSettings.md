- **Package:** NSwag.SwaggerGeneration.WebApi
- **Settings for:** [[WebApiToSwaggerGenerator]]
- **Class:** [WebApiToSwaggerGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/WebApiToSwaggerGeneratorSettings.cs) 

Inherits [JsonSchemaGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGeneratorSettings) (from the [NJsonSchema package](http://njsonschema.org)). 

**Properties:** 
- **DefaultUrlTemplate** (default: `api/{controller}/{id}`)
- **Title**: The Swagger document title
- **Description**: The Swagger document description
- **Version**: The API version (default: `1.0.0`)
- **OperationProcessors**: Processors to customize the Swagger generation of Web API operations (see [[Operation and Document Processors]])
- **DocumentProcessors**: Processors to postprocess the generated Swagger specification (see [[Operation and Document Processors]])
- **DocumentTemplate**

TODO: Update docs. There are much more settings...