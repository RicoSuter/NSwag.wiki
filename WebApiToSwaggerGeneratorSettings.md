- **Package:** NSwag.SwaggerGeneration.WebApi
- **Settings for:** [[WebApiToSwaggerGenerator]]

All available properties: 

- [WebApiToSwaggerGeneratorSettings.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.SwaggerGeneration.WebApi/WebApiToSwaggerGeneratorSettings.cs) 
- [SwaggerGeneratorSettings.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.SwaggerGeneration/SwaggerGeneratorSettings.cs)
- [JsonSchemaGeneratorSettings.cs](https://github.com/RSuter/NJsonSchema/blob/master/src/NJsonSchema/Generation/JsonSchemaGeneratorSettings.cs) (from the [NJsonSchema project](http://njsonschema.org))

## Details

Document

- **Title**: The Swagger document title
- **Description**: The Swagger document description
- **Version**: The API version (default: `1.0.0`)

Web API specific

- **DefaultUrlTemplate** (default: `api/{controller}/{id}`)

Extension points

- **OperationProcessors**: Processors to customize the Swagger generation of Web API operations (see [[Operation and Document Processors]])
- **DocumentProcessors**: Processors to postprocess the generated Swagger specification (see [[Operation and Document Processors]])

Templating

- **DocumentTemplate**