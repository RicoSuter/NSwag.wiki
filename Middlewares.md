- **Package:** NSwag.AspNet.Owin (.NET 4.5+)
- **Package:** NSwag.AspNetCore (.NETStandard 1.6+, .NET Core and .NET 4.5.1+)

Both NuGet packages provide two OWIN extension methods with the same parameter types: 

- **app.UseSwagger(assembly, settings):** Registers the Swagger generator on a given route
- **app.UseSwaggerUi(assembly, settings):** Registers the Swagger generator and [Swagger UI](http://swagger.io/swagger-ui/) on the given routes
- **app.UseSwaggerUi(settings):** Registers only the [Swagger UI](http://swagger.io/swagger-ui/) on the given route

The default routes to access the Swagger specification or Swagger UI: 

- Swagger JSON: `http://yourserver/swagger/v1/swagger.json`
- Swagger UI: `http://yourserver/swagger`

[Sample project](https://github.com/NSwag/Samples/tree/master/src/SampleWebApiCoreWithSwaggerUi)

## Usage with a custom default URL template

When you are using the Web API to Swagger generator in an MVC web application, you may have to change the URL template to the one defined in the `Startup.cs`: 

    app.UseSwaggerUi(typeof(Startup).GetTypeInfo().Assembly, new SwaggerUiSettings
    {
        DefaultUrlTemplate = "{controller}/{action}/{id?}"
    });

# Integration

See also: 
- [[OWIN Middleware in Global.asax|OwinGlobalAsax]]
- [Integrate with Asp.NET Core](#integrate-with-aspnet-core)

## 1. Install required NuGet packages

First, you need to install the required NSwag NuGet packages. 

**OWIN Middleware: Full .NET 4.5+ Framework**: 

- NSwag.AspNet.Owin

**ASP.NET Core Middleware: .NETStandard 1.6+, .NET Core and .NET 4.5.1+:** 

- NSwag.AspNetCore

## 2. Register the middleware

Register only the Swagger generator (in this example: OWIN .NET 4.5+): 

```CSharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new HttpConfiguration();

        app.UseSwagger(typeof(Startup).Assembly, new SwaggerSettings());
        app.UseWebApi(config);

        config.MapHttpAttributeRoutes();
        config.EnsureInitialized();
    }
}
```

Register the Swagger generator and Swagger UI: 

```CSharp
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new HttpConfiguration();

        app.UseSwaggerUi(typeof(Startup).Assembly, new SwaggerUiSettings());
        app.UseWebApi(config);

        config.MapHttpAttributeRoutes();
        config.EnsureInitialized();
    }
}
```

In .NET Core, the assembly can only be accessed via a call to `.GetTypeInfo()`: 

```CSharp
typeof(Startup).GetTypeInfo().Assembly
```

## 3. Configure the routing of the Swagger requests

There are two ways to do this:

**a) Pipe all request to the .NET pipeline**

In the `system.webServer` tag, set `runAllManagedModulesForAllRequests` to `true` so that all requests are piped to ASP.NET: 
	
```
<system.webServer>
	...
	<modules runAllManagedModulesForAllRequests="true">
		...
```

**b) Pipe only the Swagger request to the specific middlewares**

Important: The routes defined in the `web.config` and the `UseSwagger/UseSwaggerUi` methods must be the same: 

```
<system.webServer>
	...
	<handlers>
		...
		<add name="NSwag" path="swagger" verb="*" type="System.Web.Handlers.TransferRequestHandler" preCondition="integratedMode,runtimeVersionv4.0" />
```

# Customization

## Post process the served Swagger specification

It is possible to transform the generated Swagger specification before it is served to the client: 

```CSharp
app.UseSwagger(typeof(Startup).Assembly, 
    new SwaggerSettings
    {
        PostProcess = document => {
            document.Info.Description = "My description"; 
        }
    }
);
```

## Post process the generated Swagger operations

You can register a custom `IOperationProcessor` to transform each operation and to dynamically exclude operations from the generated Swagger specification:

```CSharp
public class MyOperationProcessor : IOperationProcessor
{
    ...
}

app.UseSwagger(typeof(Startup).Assembly, 
    new SwaggerSettings
    {
        OperationProcessors = 
        {
            new MyOperationProcessor()
        }
    }
);
```

## Enable authorization in generator and Swagger UI

### Enable OAuth2 authorization

```
app.UseSwaggerUi(typeof(Startup).Assembly, new SwaggerUiSettings
{
	OAuth2Client = new OAuth2ClientSettings
	{
		ClientId = "foo",
		ClientSecret = "bar",
		AppName = "my_app",
		Realm = "my_realm",
		AdditionalQueryStringParameters =
		{
			{ "foo", "bar" }
		}
	},
	DocumentProcessors =
	{
		new SecurityDefinitionAppender("oauth2", new SwaggerSecurityScheme
		{
			Type = SwaggerSecuritySchemeType.OAuth2,
			Description = "Foo",
			Flow = SwaggerOAuth2Flow.Implicit,
			AuthorizationUrl = "https://localhost:44333/core/connect/authorize",
			TokenUrl = "https://localhost:44333/core/connect/token",
			Scopes = new Dictionary<string,string>
			{
				{ "read", "Read access to protected resources" },
				{ "write", "Write access to protected resources" }
			}
		})
	},
	OperationProcessors =
	{
		new OperationSecurityScopeProcessor("oauth2")
	}
});
```

- [OAuth2Client](https://github.com/NSwag/NSwag/blob/master/src/NSwag.AspNetCore/OAuth2ClientSettings.cs): Defines the settings for the OAuth2 client (i.e. the Swagger UI frontend)
- [DocumentSecurityDefinitionProcessor](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/Processors/Security/DocumentSecurityDefinitionProcessor.cs): Adds a security definition to the Swagger specification
- [OperationSecurityScopeAppender](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/Processors/Security/OperationSecurityScopeProcessor.cs): Scans the AuthorizeAttribute attributes on controllers and action methods and adds the given roles as security scopes to the Swagger specification

### Enable API Key authorization

```
app.UseSwaggerUi(typeof(Startup).Assembly, new SwaggerUiSettings
{
	DocumentProcessors =
	{
		new SecurityDefinitionAppender("apikey", new SwaggerSecurityScheme
		{
			Type = SwaggerSecuritySchemeType.ApiKey,
			Name = "api_key",
			In = SwaggerSecurityApiKeyLocation.Header
		})
	}
});
```

### Hack: Ask user for client ID and client secret

To let the user enter the client ID and client secret, use the following code for now: 

```
new OAuth2ClientSettings
{
	ClientId = "\" + prompt('Please enter ClientId: ') + \"",
	ClientSecret = "\" + prompt('Please enter ClientSecret: ') + \""
}
```

# Platforms

## Integrate with Asp.NET Core

For Asp.NET Core you need to enable CamelCase JSON property name handling: 

```csharp
public class Startup
{
    ...

    public void Configure(IApplicationBuilder app)
    {
        app.UseMvc();
        app.UseSwaggerUi(typeof(Startup).GetTypeInfo().Assembly, new SwaggerUiSettings()
        {
            DefaultPropertyNameHandling = PropertyNameHandling.CamelCase,
            ...
```