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
