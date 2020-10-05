- **Package:** NSwag.Core
- **Type:** [NSwag.OpenApiDocument](https://apimundo.com/organizations/nuget-org/nuget-feeds/public/packages/NSwag.Core/versions/latest?type=NSwag.OpenApiDocument&namespace=NSwag&assembly=netstandard-2.0)

Class to describe an OpenAPI 3.0.0 or Swagger 2.0 specification. Head over to the [official OpenAPI 3 specification](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md/) for more information. 

```csharp
var url = "http://petstore.swagger.io/v2/swagger.json";
var document = await OpenApiDocument.FromUrlAsync(url);
```

To load a specification from a string use: 

```csharp
var specificationJson = "{ ... }";
var document = await OpenApiDocument.FromJsonAsync(specificationJson);
```

To convert a document to JSON, call `ToJson()`: 

```csharp
var json = document.ToJson();
```

See also [[OpenAPI 3 support]].