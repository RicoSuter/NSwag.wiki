**OpenApi 3 support is still experimental and some kinks may have to be fixed.**

The NSwag serializer supports Swagger 2.0 and OpenApi 3.0. This works by mapping all Swagger 2.0 properties to the OpenApi 3.0 properties. Depending on the serialization schema type (set in SwaggerDocument.FromJsonAsync() and ToJson()) some properties are ignored or serialized differently. The OpenApi 3.0 part of the model is the storage location and sync master if possible. 

Enable v3 generation: `settings.GeneratorSettings.SchemaType = JsonSchemaType.OpenApi3;`
and use `document.ToJson(JsonSchemaType.OpenApi3)` or `OutputType = OpenApi3` (CLI) to serialize a document as OA3

The version dependent properties: [SwaggerDocument.Serialization.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.Core/SwaggerDocument.Serialization.cs#L29)

Some sample Swagger 2.0 and OpenAPI 3.0 specifications can be compared here: https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore20/Output

To update, just start the sample app and run `Update-SwaggerSpecs.ps1`.

Epic tracking the OpenApi 3 support: https://github.com/RSuter/NSwag/issues/945