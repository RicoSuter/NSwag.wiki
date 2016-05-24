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

Class: [SwaggerToTypeScriptClientGeneratorSettings](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/CodeGenerators/TypeScript/SwaggerToTypeScriptClientGeneratorSettings.cs)
 inherits [[ClientGeneratorBaseSettings|ClientGeneratorBase]]

Properties: 

- **[TypeScriptGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/TypeScriptGenerator)**: The TypeScript DTO interface/class generator settings (implemented in NJsonSchema)
- **ClassName:** The client class name
- **Template:** 
	- **JQueryCallbacks:** The generated client class uses callbacks and JQuery for HTTP calls
	- **JQueryPromises:** The generated client class uses the promises (Q or ES polyfilled) and JQuery for HTTP calls
	- **AngularJS:** The generated client class uses the $http service from AngularJS
	- **Angular2:** The generated client class uses the http service from Angular 2
- **ModuleName:** The TypeScript module name or empty for no module declaration

## Datetime handling

- When generating DTO classes instead of interfaces, datetime values are automatically converted into a `Date` object. 
- **Angular 2:** In the Angular 2 template, you can pass a `JSON.parse` reviver function to the client which can convert datetime strings into a `Date` instance. 

## Extended classes and extension code

Settings:

- TypeScriptGeneratorSettings.ExtendedClasses
- TypeScriptGeneratorSettings.ExtensionCode

You can extend the generated classes with additional code (like partial classes). Check out the [NJsonSchema documentation](https://github.com/NJsonSchema/NJsonSchema/wiki/TypeScriptGenerator#extended-classes-and-extension-code) for more information.

### Extension code variables

In the `ExtensionCode` you can use the `{clientClasses}` variable which generates a mapping dictionary for all generated client classes. The output will look like: 

    {"PersonController": PersonController, "CompanyController": CompanyController}

When using the AngularJS template you can use this variable to automatically register all generated client classes. To do so, add the following code to your `ExtensionCode`: 

```JavaScript
var clientClasses = {clientClasses};
for (var clientClass in clientClasses) {
    if (clientClasses.hasOwnProperty(clientClass)) {
        angular.module('app').service(clientClass, ['$http', clientClasses[clientClass]]);
    } 
}
```

### Extend client classes

It is also possible to extend your client classes to add for example specific security code, caching or additional headers. If you add a client class name to the `ExtendedClasses` setting, the generator adds the two additional methods `transformOptions` and `transformResult` to the generated client class which can then be overridden with own implementations. As a sample, look at the following generated client class with extension enabled: 

```JavaScript
class PersonsClientBase {
    ...

    protected transformOptions(options: ) {
        return options;
    }

    protected transformResult(url: string, response: Response, processor: (response: Response) => any) {
        return processor(response); 
    }

    getPersons(...) {
        ...
    
        return this.http.request(url, this.transformOptions({
            ...
        })).map((response) => {
            return this.processGetPersons(url, response);
        });
    }
    
    private processGetPersons(...) {
        var customResult = this.processResponse(url, response);
        if (customResult !== undefined)
            return customResult; 
            
        ...
    }
}
```

In the extension class `PersonsClient`, you can now transform the options and change the processing of the HTTP results if required. The following code is defined in the `ExtensionCode` setting: 

```JavaScript
// Sample template: Angular2

class PersonsClient extends generated.PersonsClientBase {
    protected transformOptions(options: RequestOptionsArgs) {
        // TODO: Change options if required, for example: 
        options.headers.append("myheader", "myvalue"); // when template is Angular 2
        return options;
    }

    protected transformResult(url: string, response: Response, processor: (response: Response) => any) {
        // TODO: Return own result or throw exception to change default processing behavior, 
        // or call processor function to run the default processing logic
        console.log("Service call: " + url);
        return processor(); 
    }
}
```

The type of the `options` and `response` parameters depend on the selected template (i.e. the used framework/library). 

## Templates

Setting:

- Template

### JQueryCallbacks

Generates client classes which use JQuery for HTTP handling and simple callbacks for success and error handling. 

### JQueryPromises

Generates client classes which use JQuery for HTTP handling and JavaScript Promises to handle asynchronicity. Most modern browsers only support JavaScript ES5 which does not provide a native Promise implementation. You can choose from two promise types via the `PromiseType` setting: 

- **Promise:** Generates code which requires native Promises; use a polyfill like [ES6 Promise polyfill](https://github.com/lahmatiy/es6-promise-polyfill)
- **QPromise:** Generates code which requires the [Q promise library](https://github.com/kriskowal/q)

### AngularJS

Generates an AngularJS service class which uses the AngularJS http service.

### Angular2 

The **Angular2** template generates an Angular 2 service to access your backend. 

* Sample client class name: DataClient
* Sample TypeScript file name: serviceClients.ts
 
Usage in an Angular 2 component via dependency injection: 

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
