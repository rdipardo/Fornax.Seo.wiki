## How do I reference Fornax.Seo from an F# script ? <a id="faq"></a>

### Version 0.1.1 and earlier

1. Build the fornax tool [from source] using a .NET 5 SDK.

**Note**
The current release version at [nuget.org] will **not** work.
[Read on](#compatibility) to learn why.

2. Reference the Fornax.Seo NuGet package, e.g.

~~~fsharp
// loaders/globalloader.fsx

#r "nuget: Fornax.Seo"

open Fornax.Seo
~~~


## Why does running `fornax build` give the error message "couldn't find or load config" ?

1. Make sure that `config.fsx` wasn't deleted from the root of your project directory

2. Check for a missing or incompatible dll inside the `_lib` folder. See [this related issue][] for additional hints.


## What do you mean by "missing or incompatible dll" ? <a id="compatibility"></a>

Installing fornax with `dotnet tool install fornax` fetches the current release version from [nuget.org], which bundles its own copy of the `Fornax.Core` assembly.

This assembly's `FileVersion` property is `0.13.1`, the same as the fornax tool; another copy of `Fornax.Core.dll` that does not have the expected version number will be ignored, and the missing assembly will be reported by the cryptic `"couldn't find or load config"` error message.

Also note that NuGet's fornax tool is a .NET Core 3.1 executable, so its dependencies target a .NET Core 3.1 runtime.

If your fornax project references an assembly built with a .NET 5 SDK, it will need at least F# 5.0 to run. 
At the time of writing, fornax can't load such assemblies:

```
LOADER ERROR: Load Errors: [|input.fsx (1,1)-(1,1) interactive error Could not load file or assembly 'FSharp.Core, Version=5.0.0.0, Culture=neutral, PublicKeyToken=b03f5f7f11d50a3a'. Could not find or load a specific file. (0x80131621)|]
```

For now, you can work around this by building the fornax tool [from source].


[nuget.org]: https://www.nuget.org/packages/Fornax/
[this related issue]: https://github.com/fsharp/fssf-website/issues/3#issue-637450862
[OutputPath]: https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-properties?view=vs-2019
[from source]: https://github.com/ionide/Fornax#build-process
[heredocs.fsproj]: https://github.com/rdipardo/rdipardo.github.io/blob/2607e17e2539d4032b280d865fe4c205e7474ad6/heredocs.fsproj

