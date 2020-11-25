- **Package:** NSwag.CodeGeneration.CSharp
- **Settings:** [[CSharpControllerGeneratorSettings]]
- **Issues:** [All open issues](https://github.com/RicoSuter/NSwag/issues?q=is%3Aissue+is%3Aopen+label%3A%22project%3A+NSwag.CodeGeneration.CSharp+%28Controllers%29%22)

Generates Web API/ASP.NET Core controllers from a Swagger/OpenAPI specification.

## ASP.NET Core

To generate ASP.NET Core controllers set: 

```cs
ControllerTarget = CSharpControllerTarget.AspNetCore
ControllerBaseClass = "Microsoft.AspNetCore.Mvc.Controller"
```

### CLI example

```
dotnet "/.../dotnet-nswag.dll" openapi2cscontroller /input:https://somewhere.com/swagger.yaml /classname:MyResource /namespace:Com.Example.MyResource /output:Controllers/ResourceController.cs /UseLiquidTemplates:true /AspNetNamespace:"Microsoft.AspNetCore.Mvc" /ControllerBaseClass:"Microsoft.AspNetCore.Mvc.Controller"
```