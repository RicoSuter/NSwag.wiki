**Package:** NSwag.CodeGeneration

Inherits from [[ClientGeneratorBase]]

The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

```cs
var swaggerSpec = "{...}"; 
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

- **ClassName:** The client class name
- **ModuleName:** The TypeScript module name or empty for no module declaration
- **Template:** 
	- **JQueryCallbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **JQueryPromises:** The generated client class uses the promises (Q or ES polyfilled) and JQuery for HTTP calls
	- **AngularJS:** The generated client class uses the $http service from AngularJS
	- **Angular2:** The generated client class uses the http service from Angular 2

More information: [SwaggerToTypeScriptClientGeneratorSettings.cs](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/TypeScript/SwaggerToTypeScriptClientGeneratorSettings.cs)

## Date/time handling

- All TypeScript client classes support the default Json.NET date/time in the form `\/Date(1198908717056)\/` ([read this article for more information](http://weblogs.asp.net/bleroy/dates-and-json)) which is the [default serialization output of Json.NET](http://james.newtonking.com/archive/2009/02/20/good-date-times-with-json-net)
- **Angular 2:** In the Angular 2 template, you can pass a `JSON.parse` reviver function to the client which can convert date/time strings into a `Date` instance

## Templates

### Angular2 

The **Angular2** template generates an Angular 2 service to access your backend. 

* Sample client class name: DataClient
* Sample TypeScript file name: serviceClients.ts
 
Usage in an Angular 2 component via reflection: 

```javascript
import {HTTP_PROVIDERS} from 'angular2/http';
import {DataClient} from 'serviceClients';

@Component({
	providers: [HTTP_PROVIDERS, DataClient]
})
export class MyComponent {
	constructor(private client: DataClient) {
		...
	}
}
```
