The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

	var service = SwaggerService.FromJson("...");
	
	var generator = new SwaggerToTypeScriptGenerator(service);
	generator.Class = "MyClass";
	
	var code = generator.GenerateFile();

