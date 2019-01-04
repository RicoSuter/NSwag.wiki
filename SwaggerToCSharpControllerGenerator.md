- **Package:** NSwag.CodeGeneration.CSharp
- **Settings:** [[SwaggerToCSharpControllerGeneratorSettings]]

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