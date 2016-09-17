- **Package:** NSwag.AspNet.Owin (.NET 4.5+)
- **Package:** NSwag.AspNetCore (.NETStandard 1.6+, .NET Core and .NET 4.5.1+)

Both NuGet packages provide two OWIN extension methods with the same parameter types: 

- **app.UseSwagger(assembly, settings):** Registers the Swagger generator on a given route
- **app.UseSwaggerUi(assembly, settings):** Registers the Swagger generator and [Swagger UI](http://swagger.io/swagger-ui/) on the given routes
- **app.UseSwaggerUi(settings):** Registers only the [Swagger UI](http://swagger.io/swagger-ui/) on the given route

The default routes to access the Swagger specification or Swagger UI: 

- Swagger JSON: `http://yourserver/swagger/v1/swagger.json`
- Swagger UI: `http://yourserver/swagger`

See also: [[OWIN Middleware in Global.asax|OwinGlobalAsax]]

[Sample project](https://github.com/NSwag/Samples/tree/master/src/SampleWebApiCoreWithSwaggerUi)

## Register the middleware

Register only the Swagger generator (in this example: OWIN .NET 4.5+): 

```
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new HttpConfiguration();

        app.UseSwagger(typeof(Startup).Assembly, new SwaggerOwinSettings());
        app.UseWebApi(config);

        config.MapHttpAttributeRoutes();
        config.EnsureInitialized();
    }
}
```

Register the Swagger generator and Swagger UI: 

```
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new HttpConfiguration();

        app.UseSwaggerUi(typeof(Startup).Assembly, new SwaggerUiOwinSettings());
        app.UseWebApi(config);

        config.MapHttpAttributeRoutes();
        config.EnsureInitialized();
    }
}
```

## Post process the served Swagger specification

It is possible to transform the generated Swagger specification before it is served to the client: 

```CSharp
app.UseSwagger(typeof(Startup).Assembly, 
    new SwaggerOwinSettings
    {
        PostProcess = service => {
            service.Info.Description = "My description"; 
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
    new SwaggerOwinSettings
    {
        OperationProcessors = 
        {
            new MyOperationProcessor()
        }
    }
);
```
# Asp.NET Core

For Asp.NET Core you need to enable CamelCase JSON property name handling: 

```
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc();
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseMvc();
        app.UseSwaggerUi(typeof(Startup).GetTypeInfo().Assembly, new SwaggerUiOwinSettings
        {
            DefaultPropertyNameHandling = PropertyNameHandling.CamelCase,
            Title = "NSwag Sample API",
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
            OperationProcessors =
            {
                new OperationSecurityScopeAppender("oauth2")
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
                    Scopes = new Dictionary<string, string>
                    {
                        { "read", "Read access to protected resources" },
                        { "write", "Write access to protected resources" }
                    }
                }),
                new SecurityDefinitionAppender("apikey", new SwaggerSecurityScheme
                {
                    Type = SwaggerSecuritySchemeType.ApiKey,
                    Name = "api_key",
                    In = SwaggerSecurityApiKeyLocation.Header
                })
            }
        });
    }
}
```

# Authorization

## Enable OAuth2 authorization

```
app.UseSwaggerUi(typeof(Startup).Assembly, new SwaggerUiOwinSettings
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
		new OperationSecurityScopeAppender("oauth2")
	}
});
```

- [OAuth2Client](https://github.com/NSwag/NSwag/blob/master/src/NSwag.AspNetCore/OAuth2ClientSettings.cs): Defines the settings for the OAuth2 client (i.e. the Swagger UI frontend)
- [SecurityDefinitionAppender](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/Processors/SecurityDefinitionAppender.cs): Adds a security definition to the Swagger specification
- [OperationSecurityScopeAppender](https://github.com/NSwag/NSwag/blob/master/src/NSwag.CodeGeneration/SwaggerGenerators/WebApi/Processors/OperationSecurityScopeAppender.cs): Scans the AuthorizeAttribute attributes on controllers and action methods and adds the given roles as security scopes to the Swagger specification

## Enable API Key authorization

```
app.UseSwaggerUi(typeof(Startup).Assembly, new SwaggerUiOwinSettings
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

## Hack: Ask user for client ID and client secret

To let the user enter the client ID and client secret, use the following code for now: 

```
new OAuth2ClientSettings
{
	ClientId = "\" + prompt('Please enter ClientId: ') + \"",
	ClientSecret = "\" + prompt('Please enter ClientSecret: ') + \""
}
```