- **Package:** NSwag.AspNetCore 
    - .NETStandard 1.6+, .NET Standard 2.0, .NET Core and .NET 4.5.1+
    - Supports ASP.NET Core 2.1 - 5.0

The NuGet package provides extension methods to register the NSwag ASP.NET Core services and middlewares: 

**The middlewares are based on the [[AspNetCoreOpenApiDocumentGenerator]] class which generates OpenAPI/Swagger specifications from ASP.NET Core controllers with the ASP.NET Core API Explorer.** 

To use the middlewares, open `Startup.cs` and add the following code to `ConfigureServices()` (full samples below): 

- `services.AddOpenApiDocument(configure)` (OpenAPI v3.0.0)
- `services.AddSwaggerDocument(configure)` (Swagger v2.0): Adds a new OpenAPI/Swagger document registration to the DI system 
    - The default document name is `v1`
    - The `document` instance implements the [[AspNetCoreOpenApiDocumentGeneratorSettings]]
    - To configure multiple documents, just call the methods multiple times and define a `DocumentName` per document: 

```csharp
services.AddOpenApiDocument(document => document.DocumentName = "a");
services.AddSwaggerDocument(document => document.DocumentName = "b");
```

In `Startup.Configure()`:

- `app.UseOpenApi(configure)`: Adds the OpenAPI/Swagger document generator middleware (serves openapi.json/swagger.json). 
    - The default route is `/swagger/{documentName}/swagger.json`; when using the `{documentName}` placeholder in the `Path` setting, multiple documents can be served
- `app.UseSwaggerUi3(configure)`: 
- `app.UseReDoc(configure)`: Adds only the Swagger UI or ReDoc web UI
    - The default UI route in `Path` is `/swagger` which - in the case of Swagger UI - serves one UI with all available documents
    - The default document route in `DocumentPath` is `/swagger/{documentName}/swagger.json`

```csharp
app.UseOpenApi(); // serve documents (same as app.UseSwagger())
app.UseSwaggerUi3(); // serve Swagger UI
app.UseReDoc(); // serve ReDoc UI
```

Sample projects: 

- [Sample project: Simple Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore21/Startup.cs)
- [Sample project: Advanced Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore20/Startup.cs)
- [Sample project: API Versioning Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Generation.AspNetCore.Tests.Web/Startup.cs)
- [Sample project: Reverse Proxy Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/samples/WithMiddleware/Sample.AspNetCore21.Nginx/Startup.cs)

# Usage

## Install required NuGet packages

First, you need to install the required NSwag NuGet packages. 

- [NSwag.AspNetCore](https://www.nuget.org/packages/NSwag.AspNetCore)
- If you are using .NET Core >= v2.1 and < 3.0 with new API Explorer based generator, you may need to set the [CompatibilityVersion](https://docs.microsoft.com/en-us/aspnet/core/migration/20_21?view=aspnetcore-2.1#changes-to-startup)
- If you are using .NET Core <= v2.0 or ASP.NET Core with full .NET Framework, you may need to muanually install [Microsoft.AspNetCore.StaticFiles](https://www.nuget.org/packages/Microsoft.AspNetCore.StaticFiles)

## Register the middleware

```csharp
public class Startup
{
    ...

    public void ConfigureServices(IServiceCollection services)
    {
        services.AddMvc()
            .SetCompatibilityVersion(CompatibilityVersion.Version_2_2)
            .AddJsonOptions(options =>
            {
                // Use camel case properties in the serializer and the spec (optional)
                options.SerializerSettings.ContractResolver = new CamelCasePropertyNamesContractResolver();
                // Use string enums in the serializer and the spec (optional)
                options.SerializerSettings.Converters.Add(new StringEnumConverter());
            });

        // Add OpenAPI/Swagger document
        services.AddOpenApiDocument(); // registers a OpenAPI v3.0 document with the name "v1" (default)
        // services.AddSwaggerDocument(); // registers a Swagger v2.0 document with the name "v1" (default)
    }

    public void Configure(IApplicationBuilder app)
    {
        app.UseMvc();
        
        // Add OpenAPI/Swagger middlewares
        app.UseOpenApi(); // Serves the registered OpenAPI/Swagger documents by default on `/swagger/{documentName}/swagger.json`
        app.UseSwaggerUi3(); // Serves the Swagger UI 3 web ui to view the OpenAPI/Swagger documents by default on `/swagger`
        
        // Register the middleware before UseRouting()
        app.UseRouting();
        app.UseEndpoints(endpoints =>
        {
            endpoints.MapControllers();
        });
    }
```

# Customization

The [[AspNetCoreOpenApiDocumentGenerator]] class provides lots of customization and extension possibilities. 

## Use API Versioning

- [Sample project: API Versioning Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Generation.AspNetCore.Tests.Web/Startup.cs)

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

The API versioning has to be configured like this: 

```csharp
services.AddApiVersioning(options =>
{
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
})
.AddMvcCore()
.AddVersionedApiExplorer(options =>
{
    options.GroupNameFormat = "VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

For more information have a look at [this PR](https://github.com/RSuter/NSwag/pull/1701).

For more information on the `GroupNameFormat` property, have a look at [this comment](https://github.com/RSuter/NSwag/issues/1760#issuecomment-441109936).

## Post process the served OpenAPI/Swagger specification document

You can post process a generated document with the `PostProcess` setting from `AddSwaggerDocument()` or `UseOpenApi()` or use a custom [[Document Processor or Operation Processor|Document Processors and Operation Processors]] (recommended).

```csharp
services.AddSwaggerDocument(document =>
{
    document.PostProcess = d => 
    {
        d.Info.Title = "Hello world!";
    };
});
```

**Caution:** Only use `PostProces` from `UseOpenApi()` to transform the document related to the request. Other modifications should be done with a custom [[Document Processor or Operation Processor|Document Processors and Operation Processors]] which is added in `AddSwaggerDocument(document => document.DocumentProcessors)` or `AddSwaggerDocument(document => document.PostProcess = ...)`. The post processing in `UseOpenApi()` will not be called from the NSwag CLI or MSBuild, i.e. only when served via HTTP!

```csharp
app.UseOpenApi(settings =>
{
    settings.PostProcess = (document, request) => 
    {
        document.Host = request...
    };
});
```

The `PostProcess` and `TransformToExternalPath` config might be needed when serving through a reverse proxy. See sample: 

- [Sample project: Reverse Proxy Config (.NET Core 2.1)](https://github.com/RSuter/NSwag/tree/master/samples/WithMiddleware/Sample.AspNetCore21.Nginx/Startup.cs)

## Generate multiple OpenAPI specifications

See [sample project: Advanced Config (.NET Core 2.0)](https://github.com/RSuter/NSwag/tree/master/src/NSwag.Sample.NETCore20/Startup.cs)

## Enable authentication in generator and Swagger UI

TODO: Add PKCE Auth: https://github.com/RicoSuter/NSwag/issues/2375#issuecomment-554394786

### Add OAuth2 authentication (OpenAPI 3)

**Ensure that the page 'oauth2-redirect.html' is allowed as Redirect URL on the Swagger UI route (e.g. `https://localhost:5001/swagger/oauth2-redirect.html`).**

```Csharp
// Add security definition and scopes to document
services.AddOpenApiDocument(document =>
{
    document.AddSecurity("bearer", Enumerable.Empty<string>(), new OpenApiSecurityScheme
    {
        Type = OpenApiSecuritySchemeType.OAuth2,
        Description = "My Authentication",
        Flow = OpenApiOAuth2Flow.Implicit,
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
app.UseSwagger();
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
- [SecurityDefinitionAppender](https://github.com/RicoSuter/NSwag/blob/master/src/NSwag.Generation/Processors/Security/SecurityDefinitionAppender.cs): Adds a security definition to the OpenAPI specification
- [OperationSecurityScopeProcessor](https://github.com/RicoSuter/NSwag/blob/master/src/NSwag.Generation/Processors/Security/OperationSecurityScopeProcessor.cs) (Reflection based): Scans the AuthorizeAttribute attributes on controllers and action methods and adds the given roles as security scopes to the OpenAPI specification
- [AspNetCoreOperationSecurityScopeProcessor](https://github.com/RicoSuter/NSwag/blob/master/src/NSwag.Generation.AspNetCore/Processors/AspNetCoreOperationSecurityScopeProcessor.cs) (ASP.NET Core metadata based): For ASP.NET Core 2.2+ it is recommended to use the `AspNetCoreOperationSecurityScopeProcessor` instead of the `OperationSecurityScopeAppender` as it will use the metadata exposed by ASP.NET Core and should produce better results.

### Enable API Key authentication

```csharp
services.AddOpenApiDocument(document => 
{
    document.AddSecurity("apikey", Enumerable.Empty<string>(), new OpenApiSecurityScheme
    {
        Type = OpenApiSecuritySchemeType.ApiKey,
        Name = "api_key",
        In = OpenApiSecurityApiKeyLocation.Header
    });

    document.OperationProcessors.Add(
        new AspNetCoreOperationSecurityScopeProcessor("apikey"));
//      new OperationSecurityScopeProcessor("apikey"));
});
```

### Enable manual JWT token authentication 

You achieve this by telling NSwag to use JWT token authorization.

This applies the [security scheme](https://swagger.io/docs/specification/authentication/) to the whole document:

```csharp
services.AddMvc();
services.AddOpenApiDocument(document =>
{
    document.AddSecurity("Bearer", Enumerable.Empty<string>(), new OpenApiSecurityScheme
    {
        Type = OpenApiSecuritySchemeType.Http,
        Scheme = JwtBearerDefaults.AuthenticationScheme,
        BearerFormat = "JWT", 
        Description = "Type into the textbox: {your JWT token}."
    });

    document.OperationProcessors.Add(
        new AspNetCoreOperationSecurityScopeProcessor("Bearer"));
//      new OperationSecurityScopeProcessor("Bearer"));
});
```

As an alternative, this applies the security scheme only to the [specific operations](https://github.com/RicoSuter/NSwag/issues/2304) that require it:

```csharp
services.AddOpenApiDocument(document =>
{
    document.AddSecurity("Bearer", new OpenApiSecurityScheme
    {
        Type = OpenApiSecuritySchemeType.Http,
        Scheme = JwtBearerDefaults.AuthenticationScheme,
        BearerFormat = "JWT", 
        Description = "Type into the textbox: {your JWT token}."
    });
    document.OperationProcessors.Add(new AspNetCoreOperationSecurityScopeProcessor("Bearer"));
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

## Hosting behind a reverse proxy or as an IIS virtual application

**v13 automatically handles common proxy routes, paths and headers, see [this PR](https://github.com/RicoSuter/NSwag/pull/2196)**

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

Also see: https://github.com/RicoSuter/NSwag/pull/2196

## Generate specification via CLI

[Run a customized build](https://github.com/RSuter/NSwag/wiki/Assembly-loading#net-core) and select the assembly in NSwagStudio, create an nswag.json and execute it via CLI (`nswag run nswag.json`:  

For more info, see [[CommandLine]] or [[MSBuild]]. 

[![](https://user-images.githubusercontent.com/2603405/47795762-5d143780-dd23-11e8-849a-a56d4b1dbd42.png)](https://user-images.githubusercontent.com/2603405/47795762-5d143780-dd23-11e8-849a-a56d4b1dbd42.png)

## Generate specification in YAML format

```csharp
app.UseOpenApi(p => p.Path = "/swagger/{documentName}/swagger.yaml");
app.UseSwaggerUi3(p => p.DocumentPath = "/swagger/{documentName}/swagger.yaml");
```