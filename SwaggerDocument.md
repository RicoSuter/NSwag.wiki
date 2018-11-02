Package: **NSwag.Core**

Class to describe a OpenAPI 3.0.0 or Swagger 2.0 specification. Head over to the [official Swagger specification](http://swagger.io/specification/) for more information. 

```csharp
var url = "http://petstore.swagger.io/v2/swagger.json";
var document = await SwaggerDocument.FromUrlAsync(url);
```

To load a specification from a string use: 

```csharp
var specificationJson = "{ ... }";
var document = await SwaggerDocument.FromJsonAsync(specificationJson);
```

See also [[OpenAPI 3 support]].