- **Package:** NSwag.ApiDescription.Client
- **Open issues:** [Label NSwag.ApiDescription.Design](https://github.com/RSuter/NSwag/labels/project%3A%20NSwag.ApiDescription.Design)

In the web project: 

```
    <OpenApiRetrieveDocuments>true</OpenApiRetrieveDocuments>
    <OpenApiDocumentsDirectory>.</OpenApiDocumentsDirectory>
```

In the client project:

```
<ServiceProjectReference
 Include="../MyProjectWithApiMyProjectWithApi.csproj"
 CodeGenerator="NSwagTypescript"
 DocumentPath="MyOtherApi.json"
 Namespace="My.Custom.Namespace"
 ClassName="MyOtherApiClient"
 GenerateNSwagTypeScriptOptions="/template:Angular /OperationGenerationMode:SingleClientFromOperationId /RxJsVersion:6 /UseSingletonProvider:true /InjectionTokenType:InjectionToken" />
```

PR: https://github.com/RicoSuter/NSwag/pull/2226