**Package:** NSwag.CodeGeneration

The `WebApiToSwaggerGenerator` class is used to generate a Swagger specification from ASP.NET Web API controllers: 

```cs
var settings = new WebApiToSwaggerGeneratorSettings 
{ 
	DefaultUrlTemplate = "api/{controller}/{action}/{id}" 
};
var generator = new WebApiToSwaggerGenerator(settings);
var service = generator.GenerateForController<PersonsController>();
var swaggerSpecification = service.ToJson();
```

The generator internally uses [the JsonSchemaGenerator class (NJsonSchema project)](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGenerator) to generate the JSON Schemas the request and response DTO types.

To generate the Swagger specification for Web API controllers in an external .NET assembly, use the [[WebApiAssemblyToSwaggerGenerator]] class.

## Settings

Class: [WebApiToSwaggerGeneratorSettings](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/WebApiToSwaggerGeneratorSettings.cs) inherits [JsonSchemaGeneratorSettings](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGeneratorSettings) from the [NJsonSchema package](http://njsonschema.org)

Properties: 
- **DefaultUrlTemplate** (default: `api/{controller}/{action}/{id}`)
- **Title**: The Swagger document title
- **Description**: The Swagger document description
- **Version**: The API version (default: `1.0.0`)
- **OperationProcessors**: Processors to customize the Swagger generation of Web API operation (see [[Operation and Document Processors]])
- **DocumentProcessors**: Processors to postprocess the generated Swagger specification (see [[Operation and Document Processors]])

## Supported ASP.NET Web API attributes

- Controller classes:
    - `RoutePrefixAttribute` on the controller class
    - `DescriptionAttribute` on the controller class (used to fill the Swagger 'Summary')
- Action methods:
    - `RouteAttribute` and `ActionNameAttribute` on the action method, with support for Route constraints (e.g. `[Route("users/{id:int}"]`)
    - `DescriptionAttribute` on the action method (used as Swagger operation 'Description')
    - HTTP verb attributes: 
        - `AcceptVerbsAttribute`
        - `HttpGetAttribute`
        - `HttpPostAttribute`
        - `HttpPutAttribute`
        - `HttpDeleteAttribute`
        - `HttpOptionsAttribute`
- Action method parameters: 
    - `FromBodyAttribute` on the action method parameter
    - `ModelBinderAttribute` is currently **NOT** supported

The generator also supports data annotations, check out [this page for more information](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGenerator).  

## Supported Swagger attributes 

**ResponseTypeAttribute(httpAction, type)**

Defines the response type of a Web API action method and HTTP action. See [Specify the response type of an action](https://github.com/NSwag/NSwag/wiki/WebApiToSwaggerGenerator#specify-the-response-type-of-an-action). 

**SwaggerIgnoreAttribute()**

Excludes a Web API method from the Swagger specification. 

**SwaggerOperationAttribute(operationId)**

Defines a custom operation ID for a Web API action method.

**SwaggerTagsAttribute(tags)**

Defines the operation tags. See [Specify the operation tags](https://github.com/NSwag/NSwag/wiki/WebApiToSwaggerGenerator#specify-the-operation-tags). 

## Specify the response type of an action

Sometimes, the response type of an action method cannot be determined using reflection. As an example, this is the case when a method returns an `HttpResponseMessage`. To define the response type for the Swagger generator, you can add the `ResponseTypeAttribute` to the action method: 

```cs
[ResponseType(typeof(Person))]
public HttpResponseMessage Get(int id)
{
    ...
}
```

You can use the attribute from the `System.Web.Http.Description` namespace or the `NSwag.Annotations` NuGet package. If you use the latter attribute, you can also define result types per HTTP status code: 

```cs
[ResponseType("200", typeof(Person))]
[ResponseType("500", typeof(PersonNotFoundException))]
public HttpResponseMessage Get(int id)
{
    ...
}
```

The `ResponseTypeAttribute` with the HTTP status code parameter can be found in [the `NSwag.Annotations` NuGet package](https://www.nuget.org/packages/NSwag.Annotations/), or can implemented in your own project (it just needs the same class name and properties). The implementation can be copied [here](https://github.com/NSwag/NSwag/blob/master/src/NSwag.Annotations/ResponseTypeAttribute.cs) (the namespace can be changed).

To define an operation without a response (i.e. HTTP 204), use the `ResponseTypeAttribute` attribute and `typeof(void)`: 

```cs
[ResponseType(typeof(void))]
public HttpResponseMessage Save(Person person)
{
    ...
}
```

If the response type cannot be determined, the type of generated response will be `file`: 

```json
"responses": {
	"200": {
		"schema": {
			"type": "file"
		}
	}
}
```

## Specify the operation tags

With the `SwaggerTagsAttribute` you can specify the Swagger tags for a Web API action method: 

```
[SwaggerTags("foo", "bar")]
public void MyActionMethod() 
{
	...
}
```

If the attribute is not available, the controller name is added to the list of operation tags.

## Serve the Swagger specification from a Web API action

You can serve the Swagger specification by running the Swagger generator in a Web API action method: 

```cs
[RoutePrefix("api/MyWebApi")]
public class MyWebApiController : ApiController
{
    // TODO: Add action methods here

    private static readonly Lazy<byte[]> _swagger = new Lazy<byte[]>(() =>
    {
        var settings = new WebApiToSwaggerGeneratorSettings
        {
            DefaultUrlTemplate = "api/{controller}/{action}/{id}"
        };

        var generator = new WebApiToSwaggerGenerator(settings);
        var service = generator.GenerateForController(typeof(MyWebApiController), excludedMethodName: "Swagger");
        return Encoding.UTF8.GetBytes(service.ToJson());
    });

    [HttpGet, Route("swagger/docs/v1")]
    public ActionResult Swagger()
    {
        return new FileContentResult(_swagger.Value, "application/json");
    }
}
```

The Swagger specification can now be accessed via the path `http://myhost/api/MyWebApi/swagger/docs/v1`. 

The following code shows how to implemented a controller which serves the Swagger specification for multiple controllers: 

```csharp
public class SwaggerController : Controller
{
    private static readonly Lazy<byte[]> _swagger = new Lazy<byte[]>(() =>
    {
        var controllers = new[] { typeof(FooController), typeof(BarController) };
        var settings = new WebApiToSwaggerGeneratorSettings
        {
            DefaultUrlTemplate = "api/{controller}/{action}/{id}"
        };

        var generator = new WebApiToSwaggerGenerator(settings);
        var service = generator.GenerateForControllers(controllers, excludedMethodName: "Swagger");
        return Encoding.UTF8.GetBytes(service.ToJson());
    });

    [HttpGet, Route("/api/swagger/docs/v1")]
    public ActionResult Swagger()
    {
        return new FileContentResult(_swagger.Value, "application/json");
    }
}
```

## Full sample Web API controller

Web API Controller: 

```cs
public class PersonsController : ApiController
{
	// GET: api/Person
	public IEnumerable<Person> Get()
	{
		return new Person[]
		{
			new Person { FirstName = "Foo", LastName = "Bar"},
			new Person { FirstName = "Rico", LastName = "Suter"},
		};
	}

	// GET: api/Person/5
	public Person Get(int id)
	{
		return new Person { FirstName = "Rico", LastName = "Suter" };
	}

	// POST: api/Person
	public void Post([FromBody]Person value)
	{
	}

	// PUT: api/Person/5
	public void Put(int id, [FromBody]Person value)
	{
	}

	// DELETE: api/Person/5
	public void Delete(int id)
	{
	}

	[HttpGet]
	[Route("Calculate/{a}/{b}")]
	[Description("Calculates the sum of a, b and c.")]
	public int Calculate(int a, int b, int c)
	{
		return a + b + c; 
	}
}
```

Generated Swagger specification (TODO: Regenerate swagger, this one is outdated): 

```json
{
	"swagger": "2.0",
	"info": {
		"title": "",
		"version": ""
	},
	"schemes": [],
	"paths": {
		"api/Persons/Get": {
			"get": {
				"tags": [],
				"operationId": "GetAllAll",
				"parameters": [],
				"responses": {
					"200": {
						"schema": {
							"items": {
								"type": "object",
								"$ref": "#/definitions/Person"
							},
							"type": "array"
						}
					}
				}
			},
			"post": {
				"tags": [],
				"operationId": "GetAllAll",
				"parameters": [],
				"responses": {
					"200": {
						"schema": {
							"items": {
								"type": "object",
								"$ref": "#/definitions/Person"
							},
							"type": "array"
						}
					}
				}
			}
		},
		"api/Persons/Get/{id}": {
			"get": {
				"tags": [],
				"operationId": "Get",
				"parameters": [{
					"name": "id",
					"in": "path",
					"type": "integer"
				}],
				"responses": {
					"200": {
						"schema": {
							"type": "object",
							"$ref": "#/definitions/Person"
						}
					}
				}
			},
			"post": {
				"tags": [],
				"operationId": "Get",
				"parameters": [{
					"name": "id",
					"in": "path",
					"type": "integer"
				}],
				"responses": {
					"200": {
						"schema": {
							"type": "object",
							"$ref": "#/definitions/Person"
						}
					}
				}
			}
		},
		"api/Persons/Post": {
			"post": {
				"tags": [],
				"operationId": "Post",
				"parameters": [{
					"name": "request",
					"in": "body",
					"schema": {
						"type": "object",
						"$ref": "#/definitions/Person"
					}
				}],
				"responses": {
					"200": {
						
					}
				}
			}
		},
		"api/Persons/Put/{id}": {
			"put": {
				"tags": [],
				"operationId": "Put",
				"parameters": [{
					"name": "id",
					"in": "path",
					"type": "integer"
				},
				{
					"name": "request",
					"in": "body",
					"schema": {
						"type": "object",
						"$ref": "#/definitions/Person"
					}
				}],
				"responses": {
					"200": {
						
					}
				}
			},
			"post": {
				"tags": [],
				"operationId": "Put",
				"parameters": [{
					"name": "id",
					"in": "path",
					"type": "integer"
				},
				{
					"name": "request",
					"in": "body",
					"schema": {
						"type": "object",
						"$ref": "#/definitions/Person"
					}
				}],
				"responses": {
					"200": {
						
					}
				}
			}
		},
		"api/Persons/Delete/{id}": {
			"delete": {
				"tags": [],
				"operationId": "Delete",
				"parameters": [{
					"name": "id",
					"in": "path",
					"type": "integer"
				}],
				"responses": {
					"200": {
						
					}
				}
			},
			"post": {
				"tags": [],
				"operationId": "Delete",
				"parameters": [{
					"name": "id",
					"in": "path",
					"type": "integer"
				}],
				"responses": {
					"200": {
						
					}
				}
			}
		},
		"api/Person/Calculate/{a}/{b}": {
			"get": {
				"tags": [],
				"description": "Calculates the sum of a, b and c.",
				"operationId": "Calculate",
				"parameters": [{
					"name": "a",
					"in": "path",
					"type": "integer"
				},
				{
					"name": "b",
					"in": "path",
					"type": "integer"
				},
				{
					"name": "c",
					"in": "query",
					"type": "integer"
				}],
				"responses": {
					"200": {
						"schema": {
							"type": "integer"
						}
					}
				}
			}
		}
	},
	"definitions": {
		"SwaggerException": {
			"typeName": "SwaggerException",
			"properties": {
				"ExceptionType": {
					"type": "string"
				},
				"Message": {
					"type": "string"
				},
				"StackTrace": {
					"type": "string"
				}
			}
		},
		"Person": {
			"typeName": "Person",
			"additionalProperties": false,
			"type": "object",
			"properties": {
				"firstName": {
					"type": "string"
				},
				"LastName": {
					"type": "string"
				},
				"Cars": {
					"items": {
						"typeName": "Car",
						"type": "object",
						"$ref": "#/definitions/Car"
					},
					"type": "array"
				}
			}
		},
		"Car": {
			"typeName": "Car",
			"additionalProperties": false,
			"type": "object",
			"properties": {
				"Name": {
					"type": "string"
				},
				"Driver": {
					"typeName": "Person",
					"type": "object",
					"$ref": "#/definitions/Person"
				}
			}
		}
	},
	"responses": {
		
	},
	"securityDefinitions": {
		
	}
}
```