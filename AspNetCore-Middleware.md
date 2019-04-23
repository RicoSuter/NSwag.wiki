- **Package:** NSwag.AspNetCore (.NETStandard 1.6+, .NET Core and .NET 4.5.1+)

The NuGet package provides extension methods to register the NSwag ASP.NET Core services and middlewares: 

**The middleware is based on the [[AspNetCoreToSwaggerGenerator]] class which generates OpenAPI/Swagger specifications from ASP.NET Core controllers with the ASP.NET Core API Explorer.**

To use the middlewares, open `Startup.cs` and add the following code to `ConfigureServices()` (full samples below): 

- `services.AddOpenApiDocument(configure)` (OpenAPI v3.0.0)
- `services.AddSwaggerDocument(configure)` (Swagger v2.0): Adds a new OpenAPI/Swagger document registration to the DI system 
    - The default document name is `v1`
    - The `document` instance implements the [[AspNetCoreToSwaggerGeneratorSettings]]
    - To configure multiple documents, just call the methods multiple times and define a `DocumentName` per document: 

```csharp
services.AddOpenApiDocument(document => document.DocumentName = "a");
services.AddSwaggerDocument(document => document.DocumentName = "b");
```

In `Startup.Configure()`:

- `app.UseSwagger(configure)`: Adds the OpenAPI/Swagger document generator middleware (serves openapi.json/swagger.json). 
    - The default route is `/swagger/{documentName}/swagger.json`; when using the `{documentName}` placeholder in the `Path` setting, multiple documents are served
- `app.UseSwaggerUi3(configure)`: 
- `app.UseReDoc(configure)`: Adds only the Swagger UI/ReDoc web UI
    - The default UI route in `Path` is `/swagger` which - in the case of Swagger UI - serves one UI with all available documents
    - The default document route in `DocumentPath` is `/swagger/{documentName}/swagger.json`

Sample projects: 

- [Sample project: Simple Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore21/Startup.cs)
- [Sample project: Advanced Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore20/Startup.cs)
- [Sample project: API Versioning Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.SwaggerGeneration.AspNetCore.Tests.Web/Startup.cs)
- [Sample project: Reverse Proxy Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/samples/WithMiddleware/Sample.AspNetCore21.Nginx/Startup.cs)

# Integration

## 1. Install required NuGet packages

First, you need to install the required NSwag NuGet packages. 

- [NSwag.AspNetCore](https://www.nuget.org/packages/NSwag.AspNetCore)
- If you are using .NET Core >= v2.1 with new API Explorer based generator, you may need to set the [CompatibilityVersion](https://docs.microsoft.com/en-us/aspnet/core/migration/20_21?view=aspnetcore-2.1#changes-to-startup)
- If you are using .NET Core <= v2.0 or ASP.NET Core with full .NET Framework, you may need to muanually install [Microsoft.AspNetCore.StaticFiles](https://www.nuget.org/packages/Microsoft.AspNetCore.StaticFiles)

## 2. Register the middleware

```csharp
public class Startup
{
    ...

    public void ConfigureServices(IServiceCollection services)
    {
        // SetCompatibilityVersion is only needed for the UseSwagger() methods on ASP.NET Core >= 2.1
        services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);

        // Add OpenAPI/Swagger document
        services.AddSwaggerDocument(); // registers a Swagger v2.0 document with the name "v1" (default)
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseMvc();
        
        // Add OpenAPI/Swagger middlewares
        app.UseSwagger(); // Serves the registered OpenAPI/Swagger documents by default on `/swagger/{documentName}/swagger.json`
        app.UseSwaggerUi3(); // Serves the Swagger UI 3 web ui to view the OpenAPI/Swagger documents by default on `/swagger`
```

# Customization

The [[AspNetCoreToSwaggerGenerator]] class provides lots of customization and extension possibilities. 

## Use API Versioning

- [Sample project: API Versioning Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.SwaggerGeneration.AspNetCore.Tests.Web/Startup.cs)

Use the `ApiGroupNames` setting to select the operation version filter: 

```csharp
services.AddOpenApiDocument(document => 
{
    document.DocumentName = "v1";
    document.ApiGroupNames = new [] { "1" };
});
services.AddOpenApiDocument(document => 
{
    document.DocumentName = "v2";
    document.ApiGroupNames = new [] { "2" };
});
```

- TODO: Update from PR: https://github.com/RSuter/NSwag/pull/1701
- TODO: Update wiki according to https://github.com/RSuter/NSwag/issues/1760#issuecomment-441109936

## Post process the served Swagger specification

You can post process a generated document with the `PostProcess` setting from `AddSwaggerDocument()` or `UseSwagger()` or use a custom [[Document Processor or Operation Processor|Document Processors and Operation Processors]] (recommended).

```csharp
services.AddSwaggerDocument(document =>
{
    document.PostProcess = d => 
    {
        d.Info.Title = "Hello world!";
    };
});
```

**Caution:** Only use `PostProces` from `UseSwagger()` to transform the document related to the request. Other modifications should be done with a custom [[Document Processor or Operation Processor|Document Processors and Operation Processors]] which is added in `AddSwaggerDocument(document => document.DocumentProcessors)` or `AddSwaggerDocument(document => document.PostProcess = ...)`. The post processing in `UseSwagger()` will not be called from the NSwag CLI or MSBuild, i.e. only when served via HTTP!

```csharp
app.UseSwagger(settings =>
{
    settings.PostProcess = (document, request) => 
    {
        document.Host = request...
    };
});
```

This might be needed when serving through a reverse proxy. See sample: 

- [Sample project: Reverse Proxy Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/samples/WithMiddleware/Sample.AspNetCore21.Nginx/Startup.cs)

## Specify operation response descriptions

In ASP.NET Core you should only use ASP.NET Core attributes and avoid `SwaggerResponseAttribute`. Response description can be defined in XML docs: 

```csharp
/// <summary>
/// Creates an order 
/// </summary>
/// <param name="order"></param>
/// <response code="201">Order created</response>
/// <response code="400">Order invalid</response>
[HttpPost]
[ProducesResponseType(typeof(int), 201)]
[ProducesResponseType(typeof(IDictionary<string, string>), 400)]
public IActionResult CreateOrder()
{
    return new CreatedResult("/orders/1", 1);
}
```

## Generate multiple Swagger specifications

See [sample project: Advanced Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore20/Startup.cs)

## Enable authorization in generator and Swagger UI

### Add OAuth2 authorization

```Csharp
// Add security definition and scopes to document
services.AddOpenApiDocument(document =>
{
    document.AddSecurity("bearer", Enumerable.Empty<string>(), new SwaggerSecurityScheme
    {
        Type = SwaggerSecuritySchemeType.OAuth2,
        Description = "My Authentication",
        Flow = SwaggerOAuth2Flow.Implicit,
        Flows = new OpenApiOAuthFlows()
        {
            Implicit = new OpenApiOAuthFlow()
            {
                Scopes = new Dictionary<string, string>
                {
                    { "read", "Read access to protected resources" },
                    { "write", "Write access to protected resources" }
                },
                AuthorizationUrl = "https://localhost:44333/core/connect/authorize",
                TokenUrl = "https://localhost:44333/core/connect/token"
            },
        }
    });

    document.OperationProcessors.Add(
        new AspNetCoreOperationSecurityScopeProcessor("bearer"));
//      new OperationSecurityScopeProcessor("bearer"));
);
```

Define the configuration for the Swagger UI 3's OAuth2 client in `Startup.Configure()`:

```CSharp
app.UseSwaggerUi3(settings =>
{
    settings.OAuth2Client = new OAuth2ClientSettings
    {
        ClientId = "foo",
        ClientSecret = "bar",
        AppName = "my_app",
        Realm = "my_realm",
        AdditionalQueryStringParameters =
        {
            { "foo", "bar" }
        }
    };
});
```

- [OAuth2Client](https://github.com/NSwag/NSwag/blob/master/src/NSwag.AspNetCore/OAuth2ClientSettings.cs): Defines the settings for the OAuth2 client (i.e. the Swagger UI frontend)
- [DocumentSecurityDefinitionProcessor](https://github.com/NSwag/NSwag/blob/master/src/NSwag.SwaggerGeneration.WebApi/Processors/Security/DocumentSecurityDefinitionProcessor.cs): Adds a security definition to the Swagger specification
- [OperationSecurityScopeAppender](https://github.com/NSwag/NSwag/blob/master/src/NSwag.SwaggerGeneration.WebApi/Processors/Security/OperationSecurityScopeProcessor.cs) (Reflection based): Scans the AuthorizeAttribute attributes on controllers and action methods and adds the given roles as security scopes to the Swagger specification
- [AspNetCoreOperationSecurityScopeProcessor](https://github.com/RicoSuter/NSwag/blob/master/src/NSwag.SwaggerGeneration.AspNetCore/Processors/AspNetCoreOperationSecurityScopeProcessor.cs) (ASP.NET Core metadata based): For ASP.NET Core 2.2+ it is recommended to use the `AspNetCoreOperationSecurityScopeProcessor` instead of the `OperationSecurityScopeAppender` as it will use the metadata exposed by ASP.NET Core and should produce better results.

### Enable OAuth2 authorization (OpenAPI 3)

ConfigureServices:

```CSharp
services.AddOpenApiDocument(document =>
{
    document.DocumentProcessors.Add(new SecurityDefinitionAppender("oauth2", new SwaggerSecurityScheme
    {
        Description = "My OAuth2 Description",
        Type = SwaggerSecuritySchemeType.OAuth2,
        Flow = SwaggerOAuth2Flow.Implicit,
        Flows = new OpenApiOAuthFlows()
        {
            Implicit = new OpenApiOAuthFlow()
            {
                Scopes = new Dictionary<string, string> { { "email", "Email Address" } },
                AuthorizationUrl = "myAuthorizationUrl",
                TokenUrl = "myTokenUrl"
            }
        },
    }));
});
```

Configure:

```CSharp
app.UseSwagger();
app.UseSwaggerUi3(config => config.OAuth2Client = new NSwag.AspNetCore.OAuth2ClientSettings
{
    ClientId = "myClientId"
});
```

### Enable API Key authorization

```csharp
services.AddOpenApiDocument(document => 
{
    document.DocumentProcessors.Add(
        new SecurityDefinitionAppender("apikey", new SwaggerSecurityScheme
        {
            Type = SwaggerSecuritySchemeType.ApiKey,
            Name = "api_key",
            In = SwaggerSecurityApiKeyLocation.Header
        })
    );
    document.OperationProcessors.Add(new OperationSecurityScopeProcessor("apikey"));
});
```
### Enable JWT authorization

You achieve this by telling NSwag to use API key authorization. Inside the API key text box in the Swagger UI you will need to paste in `Bearer {your JWT key}`

```csharp
services.AddMvc();
services.AddSwaggerDocument(document =>
{
    // Add an authenticate button to Swagger for JWT tokens
    document.OperationProcessors.Add(new OperationSecurityScopeProcessor("JWT"));
    document.DocumentProcessors.Add(new SecurityDefinitionAppender("JWT", new SwaggerSecurityScheme
    {
        Type = SwaggerSecuritySchemeType.ApiKey,
        Name = "Authorization",
        In = SwaggerSecurityApiKeyLocation.Header,
        Description = "Type into the textbox: Bearer {your JWT token}."
    }));
});
```

### Hack: Ask user for client ID and client secret

To let the user enter the client ID and client secret, use the following code for now: 

```csharp
new OAuth2ClientSettings
{
    ClientId = "\" + prompt('Please enter ClientId: ') + \"",
    ClientSecret = "\" + prompt('Please enter ClientSecret: ') + \""
}
```

## Generate via CLI

[Run a customized build](https://github.com/RSuter/NSwag/wiki/Assembly-loading#net-core) and select the assembly in NSwagStudio, create an nswag.json and execute it via CLI (`nswag run nswag.json`:  

For more info, see [[CommandLine]] or [[MSBuild]]. 

[![](https://user-images.githubusercontent.com/2603405/47795762-5d143780-dd23-11e8-849a-a56d4b1dbd42.png)](https://user-images.githubusercontent.com/2603405/47795762-5d143780-dd23-11e8-849a-a56d4b1dbd42.png)

## Hosting as an IIS virtual application or behind a reverse proxy

When the application is hosted as an IIS virtual application or behind a (reverse) proxy, the request path to swagger.json is missing the path of the virtual application.
For example, https://example.com/myapi/swagger will make a request to https://example.com/swagger/v1/swagger.json

To work around this, the request can be intercepted to modify the path, as demonstrated in the [Reverse Proxy Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/samples/WithMiddleware/Sample.AspNetCore21.Nginx/Startup.cs) sample project.

```csharp
app.UseSwaggerUi3(config => config.TransformToExternalPath = (internalUiRoute, request) =>
{
    if (internalUiRoute.StartsWith("/") == true && internalUiRoute.StartsWith(request.PathBase) == false)
    {
        return request.PathBase + internalUiRoute;
    }
    else
    {
        return internalUiRoute;
    }
});
```