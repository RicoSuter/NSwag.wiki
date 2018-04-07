**OpenApi 3 support is still experimental and some kinks may have to be fixed.**

The NSwag serializer supports Swagger 2.0 and OpenApi 3.0. This works by mapping all Swagger 2.0 properties to the OpenApi 3.0 properties. Depending on the serialization schema type (set in SwaggerDocument.FromJson() and ToJson()) some properties are ignored or serialized differently. The OpenApi 3.0 part if the model is the storage location and sync master if possible. 

The version dependent properties: [SwaggerDocument.Serialization.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.Core/SwaggerDocument.Serialization.cs#L29)

Epic tracking the OpenApi 3 support: https://github.com/RSuter/NSwag/issues/945