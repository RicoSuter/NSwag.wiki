Inherits from [[ClientGeneratorBase]]

The following code generates the  C# client code and DTO classes from a given Swagger specification: 

	var service = SwaggerService.FromJson("...");
	
	var generator = new SwaggerToCSharpGenerator(service);
	generator.Class = "MyClass";
	generator.Namespace = "MyNamespace";
	
	var code = generator.GenerateFile();
	
Options: 

- **Class:** The client class name
- **Namespace:** The namespace of the client and DTO classes
- More options: [[ClientGeneratorBase]]