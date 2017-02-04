- **Package:** NSwag.CodeGeneration.CSharp
- **Class:** [SwaggerToCSharpClientGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/CSharp/SwaggerToCSharpClientGeneratorSettings.cs) 

Inherits [[SwaggerToCSharpGeneratorSettings]]

**Properties:**

- **ClientBaseClass:** Full name of the base class
- **ConfigurationClass:** Specifies the name of the configuration class (see below, requires setting the `ClientBaseClass`)
- **ExceptionClass:** The name of the generated exception classes (supports the {controller} placeholder
- **UseHttpClientCreationMethod:** Indicates whether to call CreateHttpClientAsync on the base class to create a new HttpClient instance (ClientBaseClass must be defined).
- **UseHttpRequestMessageCreationMethod:** Indicates whether to call `CreateHttpRequestMessageAsync` on the base class to create a new `HttpRequestMessage` (ClientBaseClass must be defined). 