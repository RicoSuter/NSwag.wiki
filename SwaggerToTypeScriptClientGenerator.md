- **Package:** NSwag.CodeGeneration.TypeScript
- **Settings:** [[SwaggerToTypeScriptClientGeneratorSettings]]

Inherits from [[ClientGeneratorBase]]

The following code generates the TypeScript client code and DTO interfaces from a given Swagger specification: 

```cs
var document = SwaggerDocument.FromUrl(swaggerSpecUrl);

var settings = new SwaggerToTypeScriptClientGeneratorSettings
{
	ClassName = "{controller}Client";
};

var generator = new SwaggerToTypeScriptClientGenerator(document, settings);
var code = generator.GenerateFile();
```

# Output

## Available framework/library templates

The used template can be set via the `Template` property of the [[SwaggerToTypeScriptClientGeneratorSettings]] class. 

### JQueryCallbacks

- Library: [jQuery](https://jquery.com/)
- Typings: [jquery.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/jquery/jquery.d.ts)

Generates client classes which use JQuery for HTTP handling and simple callbacks for success and error handling. 

### JQueryPromises

- Libraries: 
    - [jQuery](https://jquery.com/)
    - [ES6 Promise polyfill](https://github.com/lahmatiy/es6-promise-polyfill)
- Typings: 
    - [jquery.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/jquery/jquery.d.ts)
    - [es6-promise.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/es6-promise/es6-promise.d.ts)

Generates client classes which use JQuery for HTTP handling and JavaScript Promises to handle asynchronicity. Most modern browsers only support JavaScript ES5 which does not provide a native Promise implementation. You can choose from two promise types via the `PromiseType` setting: 

- **Promise:** Generates code which requires native Promises; use a polyfill like [ES6 Promise polyfill](https://github.com/lahmatiy/es6-promise-polyfill)
- **QPromise:** Generates code which requires the [Q promise library](https://github.com/kriskowal/q)

### AngularJS

- Typings: [angular.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/angularjs/angular.d.ts)

Generates an AngularJS service class which uses the AngularJS http service.

### Angular2 

The **Angular2** template generates an Angular 2 service to access your backend. 

**Sample**

* Client class name: DataClient
* TypeScript file name: serviceClients.ts
 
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

### Fetch

- Polyfill: 
    - [window.fetch polyfill](https://github.com/github/fetch)
    - [ES6 Promise polyfill](https://github.com/lahmatiy/es6-promise-polyfill)
- Typings: 
    - [whatwg-fetch.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/whatwg-fetch/whatwg-fetch.d.ts)
    - [es6-promise.d.ts](https://github.com/DefinitelyTyped/DefinitelyTyped/blob/master/es6-promise/es6-promise.d.ts)

Template for the official window.fetch API with promises.

### Aurelia (based on Fetch)

- Dependencies: 
    - [aurelia-framework](https://github.com/aurelia/framework)
    - [aurelia-fetch-client](https://github.com/aurelia/fetch-client)

Template for Aurelia using the `HttpClient` from `aurelia-fetch-client`. By using the `HttpClient` via dependency injection you can add global interceptors and other global configurations. 

## Datetime handling

- When generating DTO classes instead of interfaces, datetime values are automatically converted into a `Date` or MomentJS `moment` object. 

## Extended classes and extension code

Settings:

- TypeScriptGeneratorSettings.ExtendedClasses
- TypeScriptGeneratorSettings.ExtensionCode

You can extend the generated classes with additional code (like partial classes in C#). Check out [the NJsonSchema documentation](https://github.com/NJsonSchema/NJsonSchema/wiki/TypeScriptGenerator#extended-classes-and-extension-code) for more information.

### Extension code variables

In the `ExtensionCode` you can use the `{clientClasses}` variable which generates a mapping dictionary for all generated client classes. The output will look like: 

    {"PersonController": PersonController, "CompanyController": CompanyController}

When using the AngularJS template you can use this variable to register all generated client classes as Angular services. To do so, add the following code to your `ExtensionCode`: 

```JavaScript
var clientClasses = {clientClasses};
for (var clientClass in clientClasses) {
    if (clientClasses.hasOwnProperty(clientClass)) {
        angular.module('app').service(clientClass, ['$http', clientClasses[clientClass]]);
    } 
}
```

#### Extend client classes

It is possible to extend your client classes. With this mechanism, you can add specific security code, caching or additional headers. If you add a client class name to the `ExtendedClasses` setting, the generator adds the methods `transformOptions` and `transformResult` to the generated client class which can then be overridden with own implementations. As an example, look at the following generated client class with extension enabled: 

```JavaScript
// Sample template: Angular2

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
            return this.transformResult(url, (response) => this.processGetPersons(response));
        });
    }

    private processGetPersons(...) {
        ...
    }

    ...
}
```

In the extension class `PersonsClient`, you can now transform the options and change the processing of the HTTP results if required. The following code is defined in the `ExtensionCode` setting: 

```JavaScript
// Sample template: Angular2

class PersonsClient extends generated.PersonsClientBase {
    protected transformOptions(options: RequestOptionsArgs) {
        // TODO: Change options if required

        options.headers.append("myheader", "myvalue"); 
        return options;
    }

    protected transformResult(url: string, response: Response, processor: (response: Response) => any) {
        // TODO: Return own result or throw exception to change default processing behavior, 
        // or call processor function to run the default processing logic

        console.log("Service call: " + url);
        return processor(response); 
    }
}
```

The type of the `options` and `response` parameters depend on the selected template (i.e. the used framework/library). 

### Add a custom JSON.parse() reviver function

The `Angular2`, `Fetch` and `Aurelia` templates generate a protected `jsonParseReviver` field which is passed to all [JSON.parse()](https://developer.mozilla.org/de/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse) calls. This reviver field can only be set with an extension class. To do so, add your client class to the `ExtensionClasses` array setting and implement the following `ExtensionCode` (sample for the `Fetch` template): 

```ts
class GeoClient extends generated.GeoClientBase {
    constructor(baseUrl?: string, http?: { fetch(url: RequestInfo, init?: RequestInit): Promise<Response> }) {
        super(baseUrl, http);

        this.jsonParseReviver = (key: string, value: any) => {
            return value; // TODO: Transform value if necessary
        };
    }
}
```