A .nswag configuration document describes one Swagger generator/reader (input), and multiple client code generators (outputs): 

```JSON
{
  "SwaggerGenerator": {
    "WebApiToSwagger": {
      ...
    }
  }, 
  "CodeGenerators": {
    "SwaggerToCSharpClient": {
      ...
    }
  }
}
```

The available settings of the input and outputs are the same as the [[command line commands|CommandLine]]. Only outputs where the "output" setting is set (i.e. code output path) are actually executed... 