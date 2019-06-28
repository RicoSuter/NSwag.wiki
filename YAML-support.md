- **Package:** NSwag.Core.Yaml

Support in C# with the `NSwag.Core.Yaml` package.

The CLI and NSwagStudio support YAML as input. 

```csharp
var document = await OpenApiYamlDocument.FromYamlAsync("...");
var yaml = document.ToYaml();
```