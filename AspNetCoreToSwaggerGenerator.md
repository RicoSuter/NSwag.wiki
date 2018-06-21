- **Package:** NSwag.SwaggerGeneration.AspNetCore
- **Settings:** [[AspNetCoreToSwaggerGeneratorSettings]]
- **Usage:** Code (below), [[AddSwaggerWithApiExplorer()|Middlewares]]

This generator uses the [ASP.NET Core API Explorer](https://andrewlock.net/introduction-to-the-apiexplorer-in-asp-net-core/) service to generate specs and will eventually supersede the reflection based generator [[WebApiToSwaggerGenerator]]. It is recommended to use this generator for new projects and also start migrating existing projects. 

The generator can be used via middleware or CLI (project or assembly).

**The generator exposes the same extension points and behavior as the [[WebApiToSwaggerGenerator]]:**

- [NSwag specific attributes](https://github.com/RSuter/NSwag/wiki/WebApiToSwaggerGenerator#additionally-supported-attributes)

Epic: https://github.com/RSuter/NSwag/issues/999