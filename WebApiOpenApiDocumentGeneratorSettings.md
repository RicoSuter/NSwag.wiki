- **Package:** NSwag.Generation.WebApi
- **Type:** [NSwag.Generation.WebApi.WebApiOpenApiDocumentGeneratorSettings](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NSwag.Generation.WebApi/versions/latest?type=NSwag.Generation.WebApi.WebApiOpenApiDocumentGeneratorSettings&namespace=NSwag.Generation.WebApi&assembly=netstandard-2.0)
- **Settings for:** [[WebApiOpenApiDocumentGenerator]]

List of all setting properties:

- [WebApiOpenApiDocumentGeneratorSettings](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NSwag.Generation.WebApi/versions/latest?type=NSwag.Generation.WebApi.WebApiOpenApiDocumentGeneratorSettings&namespace=NSwag.Generation.WebApi&assembly=netstandard-2.0) inherits from
- [OpenApiDocumentGeneratorSettings](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NSwag.Generation/versions/latest?type=NSwag.Generation.OpenApiDocumentGeneratorSettings&namespace=NSwag.Generation&assembly=netstandard-2.0) inherits from
- [JsonSchemaGeneratorSettings](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NJsonSchema/versions/latest?type=NJsonSchema.Generation.JsonSchemaGeneratorSettings&namespace=NJsonSchema.Generation&assembly=netstandard-2.0) (from the [NJsonSchema project](http://njsonschema.org))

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