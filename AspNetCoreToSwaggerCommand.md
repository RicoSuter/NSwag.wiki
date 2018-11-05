Either provide a Project or Assembly with an ASP.NET Core `Startup` class. 

We recommend to not use any settings beside assembly/project settings and specify one of the documents which are added with `AddSwaggerDocument(document => document.DocumentName = "v1")` in your app: 

```
aspnetcore2swagger /assembly:MyAspNetCoreApp.dll /documentName:v1 /output:swagger.json
```

The command uses the [[AspNetCoreToSwaggerGenerator]]. 

See also [[Assembly loading]].