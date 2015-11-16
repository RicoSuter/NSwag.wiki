Inherits from [[ClientGeneratorBase]]

The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

	var service = SwaggerService.FromJson("...");
	
	var settings = new SwaggerToTypeScriptGeneratorSettings
	{
		ClassName = "MyClass";
	};
	
	var generator = new SwaggerToTypeScriptGenerator(service, settings);
	var code = generator.GenerateFile();

Settings (SwaggerToTypeScriptGeneratorSettings): 

- **ClassName:** The client class name
- **AsyncType:** 
	- **Callbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **Q:** The generated client class uses the Q promises library and JQuery for HTTP calls
- More settings: [[ClientGeneratorBase]]