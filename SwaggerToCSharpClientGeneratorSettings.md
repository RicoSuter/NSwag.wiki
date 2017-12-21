- **Package:** NSwag.CodeGeneration.CSharp
- **Class:** [SwaggerToCSharpClientGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration.CSharp/SwaggerToCSharpClientGeneratorSettings.cs) 

Inherits [[SwaggerToCSharpGeneratorSettings]]

**Properties:**

- **ClientBaseClass:** Full name of the base class
- **ConfigurationClass:** Specifies the name of the configuration class (see below, requires setting the `ClientBaseClass`)
- **ExceptionClass:** The name of the generated exception classes (supports the {controller} placeholder
- **InjectHttpClient:** Inject the HttpClient via constructor so that its lifetime can be handled externally
- **UseHttpClientCreationMethod:** Indicates whether to call CreateHttpClientAsync on the base class to create a new HttpClient instance (ClientBaseClass must be defined).
- **UseHttpRequestMessageCreationMethod:** Indicates whether to call `CreateHttpRequestMessageAsync` on the base class to create a new `HttpRequestMessage` (ClientBaseClass must be defined). 
- **SerializeTypeInformation :** Indicates whether the generated client will automatically use `TypeNameHandling.Auto` property of the `Newtonsoft.Json` serializer. Furthermore, this option will update the generated client code for the correct use of the property. For more information about the property see: [Newtonsoft.Json documentation](https://www.newtonsoft.com/json/help/html/T_Newtonsoft_Json_TypeNameHandling.htm)
- Many more settings