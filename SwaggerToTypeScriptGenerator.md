Inherits from [[ClientGeneratorBase]]

The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

	var service = SwaggerService.FromJson("...");
	
	var generator = new SwaggerToTypeScriptGenerator(service);
	generator.Class = "MyClass";
	
	var code = generator.GenerateFile();

Options: 

- **Class:** The client class name
- **AsyncType:** 
	- **Callbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **Q:** The generated client class uses the Q promises library and JQuery for HTTP calls
- More options: [[ClientGeneratorBase]]