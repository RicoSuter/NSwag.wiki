**Package:** NSwag.AspNet.Owin

To enable Swagger or Swagger UI use the extension methods from the NuGet package in your OWIN `Startup.cs` class: 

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