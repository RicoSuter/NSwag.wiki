TBD.

## Document Processors

TBD.

## Operation Processors

To implement a custom operation processor, just create a class which implements the interface `IOperationProcessor`: 

```CSharp
public class MyOperationProcessor : IOperationProcessor
{
    public async Task<bool> ProcessAsync(OperationProcessorContext context)
    {
        // TODO: Process context.Document
        return true; // return false to exclude the operation from the document
    }
}
```

You can register the custom `IOperationProcessor` to transform each operation:

```CSharp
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

You can also specify a operation processor for a single operation: 

```CSharp
[SwaggerOperationProcessor(typeof(MyOperationProcessor))]
public void MyOperation()
{

}
