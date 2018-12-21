- **Package:** NSwag.CodeGeneration
- **Class:** [SwaggerToCSharpGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration.CSharp/SwaggerToCSharpGeneratorSettings.cs) 

Inherits [[ClientGeneratorBaseSettings]]

**Properties:**

- **[CSharpGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/CSharpGeneratorSettings)**: The C# DTO class generator settings (implemented in NJsonSchema)
    - **Namespace:** The namespace of the client and DTO classes
- **AdditionalNamespaceUsages**
- **AdditionalContractNamespaceUsages**
- **ResponseArrayType** (default: `System.Collections.Generic.ICollection`)
- **ResponseDictionaryType** (default: `System.Collections.Generic.IDictionary`)
- **ParameterArrayType** (default: `System.Collections.Generic.IEnumerable`)
- **ParameterDictionaryType** (default: `System.Collections.Generic.IDictionary`)