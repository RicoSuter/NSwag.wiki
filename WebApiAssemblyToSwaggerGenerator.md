The following code generates a Swagger specification for a Web API controller class in an external .NET assembly: 

    var assemblyPath = "path/to/assembly.dll";
    var defaultRoute = "api/{controller}/{action}/{id}";
    
    var generator = new WebApiAssemblyToSwaggerGenerator(assemblyPath);
    var swaggerService = generator.Generate("MyWebApiControllerName", defaultRoute); 

    var swaggerJson = swaggerService.ToJson();

The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded. 

The generator uses the [[WebApiToSwaggerGenerator]] generator to produce the Swagger specification.

Also check out the page [[T4]] which describes how to generate client code with Visual Studio T4 templates. 