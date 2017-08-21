TBD.

## Document Processors

TBD.

## Operation Processors

You can register a custom `IOperationProcessor` to transform each operation and to dynamically exclude operations from the generated Swagger specification:

```CSharp
public class MyOperationProcessor : IOperationProcessor
{
    public async Task<bool> ProcessAsync(OperationProcessorContext context)
    {
        // TODO: Process context.Document
        return true; // return false to exclude the operation from the document
    }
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
