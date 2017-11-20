- **Package:** NSwag.Commands
- **Command:** [WebApiToSwaggerCommand.cs](https://github.com/RSuter/NSwag/blob/master/src/NSwag.Commands/Commands/SwaggerGeneration/WebApiToSwaggerCommand.cs)

The `WebApiToSwaggerCommand` class generates a Swagger specification for a Web API controller which is loaded from an external .NET assembly. 

The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded. 

The generator uses the [[WebApiToSwaggerGenerator]] generator to produce the Swagger specification.

**Important: Because the settings have to be serialized and passed to the AppDomain/AssemblyLoadContext you cannot use setting properties with custom type extensions (TypeMappers, SchemaNameGenerator, TypeNameGenerator, etc.)**

More information about the [[Assembly loading]].

This command is called by NSwagStudio and NSwag.exe (command line tool, NPM, NSwag.MSBuild) to load assemblies and generate Swagger specs. 