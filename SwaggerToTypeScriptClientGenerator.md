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
	- **AngularJS:** The generated client class uses the $http service from AngularJS
	- **Angular2:** The generated client class uses the http service from Angular 2

- More settings: [[ClientGeneratorBase]]

## Templates
### Angular2 

The **Angular2** template generates an Angular 2 service to access your backend. 

* Sample client class name: DataClient
* Sample TypeScript file name: serviceClients.ts
 
Usage in an Angular 2 component via reflection: 

	import {DataClient} from 'serviceClients';
	import {HTTP_PROVIDERS} from 'angular2/http';

	@Component({
		...
		providers: [HTTP_PROVIDERS, DataClient]
	})
	export class MyComponent {
		constructor(private client: DataClient) {
                     ...
                }
        }