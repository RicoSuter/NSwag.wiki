- **Package:** NSwag.CodeGeneration
- **Settings for:** [[SwaggerToTypeScriptClientGenerator]]
- **Class:** [SwaggerToTypeScriptClientGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration.TypeScript/SwaggerToTypeScriptClientGeneratorSettings.cs)

Inherits [[ClientGeneratorBaseSettings]]

**Properties:** 

- **[TypeScriptGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/TypeScriptGenerator)**: The TypeScript DTO interface/class generator settings (implemented in NJsonSchema)
- **ClassName:** The client class name. If multiple classes are generated, the placeholder `{controller}` is replaced with the name of the controller. 
- **Template:** [More information...](https://github.com/NSwag/NSwag/wiki/SwaggerToTypeScriptClientGenerator#templates)
	- **JQueryCallbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **JQueryPromises:** The generated client class uses the promises (Q or ES polyfilled) and JQuery for HTTP calls
	- **AngularJS:** The generated client class uses the $http service from AngularJS
	- **Angular:** The generated client class uses the http service from Angular 2
	- **Fetch:** Uses the window.fetch API and ES6 promises
	- **Aurelia:** Uses the fetch client of aurelia
- **ModuleName:** The TypeScript module name or empty for no module declaration
- **WrapDtoExceptions:** Specifies whether DTO exceptions are wrapped in a SwaggerError instance or thrown directly (default: false). 

For more properties: [SwaggerToTypeScriptClientGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration.TypeScript/SwaggerToTypeScriptClientGeneratorSettings.cs)

