All NSwag executables load Web API assemblies in a separate AppDomain (full .NET) or AssemblyLoadContext (.NET Core) to avoid assembly conflicts. This process is very useful, because the Swagger spec must not be produced in a running ASP.NET process, but can also be generated externally (e.g. via command line). However, this process may be tricky - for example because some required DLLs are missing or NSwag runs with newer versions of libraries than the loaded Web API assembly. 

This page gives you some tips how to properly configure NSwag to load assemblies

- [[WebApiAssemblyToSwaggerGenerator class|WebApiAssemblyToSwaggerGenerator]]: Uses AppDomain or AssemblyLoadContext depending in which environment (full .NET, .NET Core) it is running
- [[NSwagStudio]]: AppDomain only, NSwagStudio always runs with the full .NET framework, preferably in x64 mode
- [[NSwag.NPM|CommandLine]]: AppDomain or AssemblyLoadContext via `/runtime:core` switches
- [[NSwag.MSBuild|MSBuild]]: AppDomain or AssemblyLoadContext via different `${NSwagExe}` properties

The important settings for loading assemblies are: 

- **AssemblyPaths:** Specifies the paths to DLLs (usually only one) where the controller types are found. All required dependent assemblies are looked up in the same directory or subdirectories. 
- **ReferencePaths:** Specifies paths to directories where additional dependent assemblies are looked up. 
- **ConfigurationPath:** The path to the app.config or web.config, this is usually not needed but may avoid problems if binding redirects are needed

# .NET Core

**Important:** In order to make this work with a host running with the full .NET framework, NSwagStudio, NSwag.exe or the NSwag library host needs to run in x64 mode (check NSwagStudio window title or NSwag.exe header output).

**.NET Core 1.0**

To generate the Swagger specification for a controller in a .NET Core assembly, follow these steps: 

1. Right-click your ASP.NET Core Web API project and select "Publish..." to publish your project to the file system (publishes all necessary .dll to your file system). 
2. Conigure NSwag (the Web API assembly input settings):  
    - **AssemblyPath:** `C:\Projects\MyApplication\bin\Debug\MyApplication.dll`
    - **ReferencePaths:** 
        - `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\1.0.0` 
            - Use the same .NET Core Framework version as your application
            - This directory contains the .NET Core system assemblies in the x64 (this is why the host must be running in x64 mode)
        - `C:\Projects\MyApplication\bin\Release\PublishOutput`
    - **ConfigurationPath (path to Web.config):** `C:\Projects\MyApplication\web.config`
    - Set `IsAspNetCore` setting to true

**Sample configuration in NSwagStudio for a .NET Core Web API assembly:**

![](WebApiAssemblyToSwaggerGenerator_ConfigNetCore.png)

**.NET Core 1.1**

First publish your project with `dotnet publish`, then add the DLL with the controllers to the **AssemblyPaths** from the publish output directory. 

**.NET Core 2.0**

Because a ASP.NET Core 2.0 is not published with all required DLLs, you have to add the following config to your .csproj: 

    <PublishWithAspNetCoreTargetManifest>false</PublishWithAspNetCoreTargetManifest>

This makes the compiler output all required DLLs to the output directory. If you want to fully publish only once, use: 

    dotnet publish --self-contained --runtime your_runtime

See the [.NET Core Runtime IDentifier (RID) catalog](https://docs.microsoft.com/en-us/dotnet/core/rid-catalog) for more information about runtimes.

## Troubleshooting

**Could not load type X from assembly Y**

- Check if the assembly Y is in the output directory or in one of the directories of **ReferencePaths**, otherwise use `dotnet publish` to publish all required DLLs (also try `--self-contained` for .NET Core 2.0)
- Try adding the full path to the missing DLL in **AssemblyPaths** **BEFORE** the DLL with the controller classes

![](WebApiAssemblyToSwaggerGenerator_ConfigNetCore_Fix1.png)

- Try adding `C:\Program Files\dotnet\shared\Microsoft.NETCore.App\2.0.0` (replace "2.0.0" with your .NET Core version) to **ReferencePaths**