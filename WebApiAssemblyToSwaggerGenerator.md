The following code generates a Swagger specification for a Web API controller type in an external .NET assembly: 

    var generator = new WebApiAssemblyToSwaggerGenerator("path/to/assembly.dll");
    return generator.FromWebApiAssembly("MyWebApiControllerName", "api/{controller}/{action}/{id}").ToJson();

The external assembly is loaded in a seperate AppDomain so that there are no type collisions and the assembly can be correctly unloaded.