**Package:** NSwag.CodeGeneration

Inherits from [[ClientGeneratorBase]]

The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

```cs
var swaggerSpec = "{}"; 
var service = SwaggerService.FromJson(swaggerSpec);

var settings = new SwaggerToTypeScriptGeneratorSettings
{
	ClassName = "MyClass";
};

var generator = new SwaggerToTypeScriptGenerator(service, settings);
var code = generator.GenerateFile();
```

## Settings

Base settings: [[ClientGeneratorBase]]

- **[TypeScriptGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/TypeScriptGenerator)**: The TypeScript DTO interface/class generator settings (implemented in NJsonSchema)
- **ClassName:** The client class name
- **Template:** 
	- **JQueryCallbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **JQueryPromises:** The generated client class uses the promises (Q or ES polyfilled) and JQuery for HTTP calls
	- **AngularJS:** The generated client class uses the $http service from AngularJS
	- **Angular2:** The generated client class uses the http service from Angular 2
- **ModuleName:** The TypeScript module name or empty for no module declaration

More information: [SwaggerToTypeScriptClientGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/TypeScript/SwaggerToTypeScriptClientGeneratorSettings.cs)

## Datetime handling

- When generating classes instead of interfaces, datetime values are automatically converted to a `Date` object. 
- **Angular 2:** In the Angular 2 template, you can pass a `JSON.parse` reviver function to the client which can convert datetime strings into a `Date` instance. 

## Class mappings and additional code (experimenal)

Generated TypeScript classes can be extended with class mappings (same functionality as partial classes in C#). A class mapping generates a module import and all instantiations of the class are replaced with the target class. A configuration may look like this: 

	[
		{
			"Class": "Person",
			"TargetClass": "MyPerson"
		},
		{
			"Class": "Car",
			"TargetClass": "MyCar"
		}
	]
	
Now both the classes can be implemented in an additional file which must be appended to the generated code using the `AdditionalCode` configuration: 

	import generated = require("myclasses");

	export class MyPerson extends generated.Person {
		get name() {
			return this.firstName + " " + this.lastName;
		}
	}
	
	export class MyCar extends generated.Car {
			
	}
	
The `generated` import is automatically removed before the code is appended. 

## Templates

### Angular2 

The **Angular2** template generates an Angular 2 service to access your backend. 

* Sample client class name: DataClient
* Sample TypeScript file name: serviceClients.ts
 
Usage in an Angular 2 component via reflection: 

```javascript
import {HTTP_PROVIDERS} from '@angular/http';
import {DataClient} from 'serviceClients';

@Component({
	providers: [HTTP_PROVIDERS, DataClient]
})
export class MyComponent {
	constructor(public client: DataClient) {
		...
	}

	getData() {
		this.client.getData().subscribe(data => {
			// process data
		}, error => {
			// process error
		});
	}
}
```
