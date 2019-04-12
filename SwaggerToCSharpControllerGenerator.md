- **Package:** NSwag.CodeGeneration.CSharp
- **Settings:** [[SwaggerToCSharpControllerGeneratorSettings]]
- **Issues:** [All open issues](https://github.com/RicoSuter/NSwag/issues?q=is%3Aissue+is%3Aopen+label%3A%22project%3A+NSwag.CodeGeneration.CSharp+%28Controllers%29%22)

Generates Web API/ASP.NET Core controllers from a Swagger specification.

## ASP.NET Core

To generate ASP.NET Core controllers set: 

- UseLiquidTemplates = true
- AspNetNamespace = "Microsoft.AspNetCore.Mvc"
- ControllerBaseClass = "Microsoft.AspNetCore.Mvc.Controller"

### Example
```
dotnet "/.../dotnet-nswag.dll" swagger2cscontroller /input:https://somewhere.com/swagger.yaml /classname:MyResource /namespace:Com.Example.MyResource /output:Controllers/ResourceController.cs /UseLiquidTemplates:true /AspNetNamespace:"Microsoft.AspNetCore.Mvc" /ControllerBaseClass:"Microsoft.AspNetCore.Mvc.Controller"
```