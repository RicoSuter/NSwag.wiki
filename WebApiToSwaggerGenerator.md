The `WebApiToSwaggerGenerator` generates a Swagger specification from a Web API controller type: 

    var settings = new WebApiToSwaggerGeneratorSettings 
    { 
        DefaultUrlTemplate = "api/{controller}/{action}/{id}" 
    };
    var generator = new WebApiToSwaggerGenerator(settings);
    var service = generator.GenerateForController<PersonsController>();
    var swaggerSpecification = service.ToJson();

You should use [[WebApiAssemblyToSwaggerGenerator]] to generate the Swagger specification for a type in an external .NET DLL. The generator uses [the NJsonSchema JsonSchemaGenerator](https://github.com/NJsonSchema/NJsonSchema/wiki/JsonSchemaGenerator) to generate the JSON Schema for the .NET types.

**Supported ASP.NET Web API attributes**:

- Controller classes
    - `RoutePrefixAttribute` on the controller class
    - `DescriptionAttribute` on the controller class (used as Swagger 'Summary')
- Action methods
    - `RouteAttribute` and `ActionNameAttribute` on the action method, with support for Route constraints (e.g. `[Route("users/{id:int}"]`)
    - `DescriptionAttribute` on the action method (used as Swagger operation 'Description')
    - `HttpGetAttribute`, `HttpPostAttribute`, `HttpPutAttribute`, `HttpDeleteAttribute`, `HttpOptionsAttribute`, `AcceptVerbsAttribute`
- Action method parameters: 
    - `FromBodyAttribute` on the action method parameter
    - `ModelBinderAttribute` is currently **NOT** supported

## Serve the Swagger specification from Web API action

The generator is mainly used to expose a Swagger specification via an Web API action method: 

    public class MyWebApiController : ApiController
    {
        // TODO: Add action methods here
	
        [HttpGet]
        public HttpResponseMessage Swagger()
        {
            var defaultRoute = Configuration.Routes
                .First(r => !string.IsNullOrEmpty(r.RouteTemplate)).RouteTemplate;

            var settings = new WebApiToSwaggerGeneratorSettings 
            {
                DefaultUrlTemplate = defaultRoute
            }
				
            var generator = new WebApiToSwaggerGenerator(settings);
            var service = generator.Generate(GetType(), "Swagger");

            return new HttpResponseMessage 
            { 
                Content = new StringContent(service.ToJson(), Encoding.UTF8) 
            };
        }
    }

## Specify the response type

Sometimes, the response type of an action method cannot be read using reflection. As an example, this is the case when a method returns an `HttpResponseMessage`. To let the Swagger generator know the response type, you can add the `ResponseTypeAttribute` to the action method: 

	[ResponseType(typeof(Person))]
	public HttpResponseMessage Get(int id)
	{
		...
	}

You can use the attribute from the `System.Web.Http.Description` namespace or the `NSwag.Annotations` assembly. If you use the latter attribute, you can also define result types per HTTP status code: 

	[ResponseType("200", typeof(Person))]
	[ResponseType("500", typeof(PersonNotFoundException))]
	public HttpResponseMessage Get(int id)
	{
		...
	}

The `ResponseTypeAttribute` with the HTTP status code parameter can be found in the [`NSwag.Annotations` NuGet package](https://www.nuget.org/packages/NSwag.Annotations/), or implemented in your own project (it just needs the same class name and properties). The implementation can be copied [here](https://github.com/NSwag/NSwag/blob/master/src/NSwag.Annotations/ResponseTypeAttribute.cs) (the namespace can be changed).

To define an operation without response (i.e. HTTP 204), use the `ResponseTypeAttribute` attribute and `typeof(void)`: 

	[ResponseType(typeof(void))]
	public HttpResponseMessage Save(Person person)
	{
		...
	}

If the response type cannot be determined, the generated response will be of type `file`: 

	"responses": {
	  "200": {
		"schema": {
		  "type": "file"
		}
	  }
	}
    
## Generate Swagger for .NET Core ASP.NET project

To generate the Swagger specification from a .NET Core assembly just follow these steps: 

1. Open project projerties and enable `Produce outputs on build` in the "Build" tab
2. Compile your project so that the outputs are available
3. Right-click your project and select "Publish..." and publish your project to the file system.
4. In the NSwag Studio or the command line tools use the following settings: 
    - `ReferencePaths`: `MyApplication\Debug\PublishOutput\approot\packages`
    - `AssemblyPath`: `MyApplication\Debug\dnxcore50\MyApplication.dll`

## Full sample Web API controller

Web API Controller: 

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

Generated Swagger specification: 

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
			"parameters": [
			  {
				"name": "id",
				"in": "path",
				"type": "integer"
			  }
			],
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
			"parameters": [
			  {
				"name": "id",
				"in": "path",
				"type": "integer"
			  }
			],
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
			"parameters": [
			  {
				"name": "request",
				"in": "body",
				"schema": {
				  "type": "object",
				  "$ref": "#/definitions/Person"
				}
			  }
			],
			"responses": {
			  "200": {}
			}
		  }
		},
		"api/Persons/Put/{id}": {
		  "put": {
			"tags": [],
			"operationId": "Put",
			"parameters": [
			  {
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
			  }
			],
			"responses": {
			  "200": {}
			}
		  },
		  "post": {
			"tags": [],
			"operationId": "Put",
			"parameters": [
			  {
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
			  }
			],
			"responses": {
			  "200": {}
			}
		  }
		},
		"api/Persons/Delete/{id}": {
		  "delete": {
			"tags": [],
			"operationId": "Delete",
			"parameters": [
			  {
				"name": "id",
				"in": "path",
				"type": "integer"
			  }
			],
			"responses": {
			  "200": {}
			}
		  },
		  "post": {
			"tags": [],
			"operationId": "Delete",
			"parameters": [
			  {
				"name": "id",
				"in": "path",
				"type": "integer"
			  }
			],
			"responses": {
			  "200": {}
			}
		  }
		},
		"api/Person/Calculate/{a}/{b}": {
		  "get": {
			"tags": [],
			"description": "Calculates the sum of a, b and c.",
			"operationId": "Calculate",
			"parameters": [
			  {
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
			  }
			],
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
	  "responses": {},
	  "securityDefinitions": {}
	}