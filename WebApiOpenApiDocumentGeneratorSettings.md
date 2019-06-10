- **Package:** NSwag.Generation.WebApi
- **Settings for:** [[WebApiOpenApiDocumentGenerator]]

All available properties: 

- [WebApiOpenApiDocumentGeneratorSettings.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.Generation.WebApi/WebApiOpenApiDocumentGeneratorSettings.cs) 
- [SwaggerGeneratorSettings.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.Generation/SwaggerGeneratorSettings.cs)
- [JsonSchemaGeneratorSettings.cs](https://github.com/RSuter/NJsonSchema/blob/master/src/NJsonSchema/Generation/JsonSchemaGeneratorSettings.cs) (from the [NJsonSchema project](http://njsonschema.org))

## Details

Document

- **Title**: The Swagger document title
- **Description**: The Swagger document description
- **Version**: The API version (default: `1.0.0`)

Web API specific

- **DefaultUrlTemplate** (default: `api/{controller}/{id}`)

Extension points

- **OperationProcessors**: Processors to customize the Swagger generation of Web API operations (see [[Document Processors and Operation Processors]])
- **DocumentProcessors**: Processors to postprocess the generated Swagger specification (see [[Document Processors and Operation Processors]])

Templating

- **DocumentTemplate**