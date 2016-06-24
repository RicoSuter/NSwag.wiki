- **Package:** NSwag.AspNet.Owin (.NET 4.5+)
- **Package:** NSwag.AspNetCore (.NETStandard 1.5, .NET Core)

Both NuGet packages provide two OWIN extension methods: 

- UseSwagger: Registers the Swagger generator on a given route
- UseSwaggerUi: Registers the Swagger generator and [Swagger UI](http://swagger.io/swagger-ui/) on the given routes

## Usage (OWIN .NET 4.5+)

Register only the Swagger generator: 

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

The default routes: 

- Swagger JSON: `/swagger/v1/swagger.json`
- Swagger UI: `/swagger`

## Transform the served Swagger spec

It is possible to transform the generated Swagger specification: 

```
var settings = SwaggerOwinSettings
{
    SwaggerServiceTransformer = new MySwaggerServiceTransformer()
}

app.UseSwagger(typeof(Startup).Assembly, new SwaggerUiOwinSettings());
```

The `MySwaggerServiceTransformer`: 

```
public class MySwaggerServiceTransformer : ISwaggerServiceTransformer
{
    void Transform(SwaggerService service)
    {
        service.Info.Title = "My RESTful service"; 
    }
}
```