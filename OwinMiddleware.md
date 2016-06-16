- **Package:** NSwag.AspNet.Owin (.NET 4.5+)
- **Package:** NSwag.AspNetCore (.NETStandard 1.5, .NET Core)

The NuGet package `NSwag.AspNet.Owin` provides two OWIN extension methods: 

- UseSwagger: Registers the Swagger generator on a given route
- UseSwaggerUi: Registers the Swagger generator and [Swagger UI](http://swagger.io/swagger-ui/) on the given routes

## Usage

Register only the Swagger generator: 

```
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        var config = new HttpConfiguration();

        app.UseSwagger(typeof(Startup).Assembly, new WebApiToSwaggerGeneratorSettings());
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

        app.UseSwaggerUi(typeof(Startup).Assembly, new WebApiToSwaggerGeneratorSettings());
        app.UseWebApi(config);

        config.MapHttpAttributeRoutes();
        config.EnsureInitialized();
    }
}
```

The default routes: 

- Swagger JSON: `/swagger/v1/swagger.json`
- Swagger UI: `/swagger/ui`