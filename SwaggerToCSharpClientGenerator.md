Inherits from [[ClientGeneratorBase]]

The following code generates the C# client code and DTO classes from a given Swagger specification: 

	var service = SwaggerService.FromJson("...");
	
	var settings = new SwaggerToCSharpGeneratorSettings
	{
		ClassName = "MyClass", 
		Namespace = "MyNamespace"
	};
	
	var generator = new SwaggerToCSharpGenerator(service, settings);	
	var code = generator.GenerateFile();
	
Settings ([[SwaggerToCSharpClientGeneratorSettings]]): 

- **ClassName:** The client class name
- **Namespace:** The namespace of the client and DTO classes
- **ClientBaseClass**
- **UseHttpClientCreationMethod**
- **AdditionalNamespaceUsages**
- More settings: [[ClientGeneratorBase]]