- **Package:** NSwag.Core.Yaml

Support in C# with the `NSwag.Core.Yaml` package.

The CLI and NSwagStudio should support YAML as input. 

```csharp
var document = await SwaggerDocumentYaml.FromYamlAsync("...");
var yaml = document.ToYaml();
```