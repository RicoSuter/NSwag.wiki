- **Package:** NSwag.CodeGeneration
- **Class:** [SwaggerToCSharpGeneratorSettings](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/CSharp/SwaggerToCSharpGeneratorSettings.cs) 

Inherits [[SwaggerToCSharpGeneratorSettings]]

**Properties:**

- **[CSharpGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/CSharpGenerator)**: The C# DTO class generator settings (implemented in NJsonSchema)
    - **Namespace:** The namespace of the client and DTO classes
- **ClassName:** The client class name
- **AdditionalNamespaceUsages**
- **ClientBaseClass:** Full name of the base class
- **UseHttpClientCreationMethod:** Indicates whether to call CreateHttpClientAsync on the base class to create a new HttpClient instance.
- **ConfigurationClass:** Specifies the name of the configuration class (see below, requires setting the `ClientBaseClass`)