- **Package:** NSwag.CodeGeneration
- **Class:** [CSharpGeneratorBaseSettings.cs](https://github.com/RicoSuter/NSwag/blob/master/src/NSwag.CodeGeneration.CSharp/CSharpGeneratorBaseSettings.cs) 

Inherits [[ClientGeneratorBaseSettings]]

**Properties:**

- **[CSharpGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/CSharpGeneratorSettings)**: The C# DTO class generator settings (implemented in NJsonSchema)
    - **Namespace:** The namespace of the client and DTO classes
- **AdditionalNamespaceUsages:** The additional namespace usages.
- **AdditionalContractNamespaceUsages:** The additional contract namespace usages.
- **ResponseArrayType:** The generic array .NET type of operation responses (default: 'System.Collections.Generic.ICollection').
- **ResponseDictionaryType:** The generic dictionary .NET type of operation responses (default: 'System.Collections.Generic.IDictionary').
- **ParameterArrayType:** The generic array .NET type of operation parameters (default: 'System.Collections.Generic.IEnumerable').
- **ParameterDictionaryType:** The generic dictionary .NET type of operation parameters (default: 'System.Collections.Generic.IDictionary').