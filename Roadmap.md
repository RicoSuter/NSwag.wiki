This roadmap may change. 

## NSwag v14

https://github.com/RicoSuter/NSwag/issues/2181

## NSwag v13

https://github.com/RSuter/NSwag/issues/1700

## NSwag v12 and NJsonSchema v10

https://github.com/RSuter/NSwag/issues/984

- [x] **Support for OpenAPI/Swagger 3.0**: https://github.com/RSuter/NSwag/issues/945
- [x] **Use Api Explorer (ASP.NET Core)**: https://github.com/RSuter/NSwag/issues/999
- [x] **New template engine**: Use [DotLiquid](https://github.com/dotliquid/dotliquid) as template engine instead of T4 (.NET Standard 1.3): 
    - Clean up template models as they "officially" become public API
    - Add more extension points and add support for file-based template overrides (for much more customizations)
    - **DONE:** First implementation can be enabled with UseLiquidTemplates and used with TemplateDirectory (NJS)
    - https://github.com/RSuter/NSwag/issues/263
- [ ] Real TypeScript integration tests (i.e. create Angular and Fetch projects with unit tests calling the api) **help wanted**
- [ ] Generate artifacts (i.e. classes/interfaces) instead of a single file (TS & CS)
    - This way you can generate files into different projects
    - Source control diffing is more clear
    - Custom namespace per artifact and correct imported namespaces
- [ ] Fix $ref loading in NJS (try to use lazy deserialization for "definitions", etc)

## NSwag v11 and NJsonSchema v9

- [x] Add support for .NET Core 1.0/1.1/2.0 (please report any problems)
- [x] Migrate tooling to .NET Standard: Currently we are using PCL 259 which is the same as .NET Standard 1.0 for the user. 
    - https://github.com/rsuter/NJsonSchema/tree/netstandard
- [x] NJsonSchema: Use ContractResolver instead of only reflection
    - https://github.com/RSuter/NJsonSchema/issues/321
