- **Package:** NSwag.SwaggerGeneration.AspNetCore
- **Settings:** [[AspNetCoreToSwaggerGeneratorSettings]]
- **Usage:** Via code (below) or middleware: [[AddOpenApiDocument(), AddSwaggerDocument(), UseSwagger()|AspNetCore Middleware]]

This generator uses the [ASP.NET Core API Explorer](https://andrewlock.net/introduction-to-the-apiexplorer-in-asp-net-core/) service to generate specs and will eventually supersede the reflection based generator [[WebApiToSwaggerGenerator]]. It is recommended to use this generator for new projects and also start migrating existing projects. 

The generator can be used via middleware or CLI (project or assembly).

**Important:** If you run this generator via [[NSwag.MSBuild|MSBuild]] as part of your csproj build (after build target), you need to set NoBuild to true to avoid endless build recursions...

**Remarks:** If you are using .NET Core >= v2.1, you may need to set the [CompatibilityVersion](https://docs.microsoft.com/en-us/aspnet/core/migration/20_21?view=aspnetcore-2.1#changes-to-startup).

**The generator exposes the same extension points and behavior as the [[WebApiToSwaggerGenerator]]:**

- [NSwag specific attributes](https://github.com/RSuter/NSwag/wiki/WebApiToSwaggerGenerator#additionally-supported-attributes)

Epic: https://github.com/RSuter/NSwag/issues/999

TODO: Improve this page (copy over docs)