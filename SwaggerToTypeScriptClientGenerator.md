Inherits from [[ClientGeneratorBase]]

The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

	var service = SwaggerService.FromJson("...");
	
	var settings = new SwaggerToTypeScriptGeneratorSettings
	{
		ClassName = "MyClass";
	};
	
	var generator = new SwaggerToTypeScriptGenerator(service, settings);
	var code = generator.GenerateFile();

Settings ([[SwaggerToTypeScriptClientGeneratorSettings]]): 

- **ClassName:** The client class name
- **ModuleName:** The TypeScript module name or empty for no module declaration
- **Template:** 
	- **JQueryCallbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **JQueryPromises:** The generated client class uses the promises (Q or ES polyfilled) and JQuery for HTTP calls
	- **Angular:** The generated client class uses the $http service from AngularJS
	- **Angular2:** The generated client class uses the http service from Angular 2

Usage of the Angular2 client: 

        import {DataClient} from 'serviceClients';
        
        @Component({
            ...
            providers: [
                provide(DataClient, { useClass: DataClient })
            ]
        })
        export class MyComponent {
            constructor( @Inject(DataClient) public client: DataClient) {
            
            }
            
            ...
- More settings: [[ClientGeneratorBase]]