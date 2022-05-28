## How do I reference Fornax.Seo from an F# script ? <a id="faq"></a>

### Fornax 0.14.0 and later

Simply follow the example in [the README]

### Earlier versions

#### DEPRECATED

> Since [Fornax 0.14.2], the Fornax.Core assembly is __*not*__ interchangeable

Fornax versions prior to 0.14.0 target the .NET Core 3.1 runtime, which means:

- Fornax.Seo can't be referenced as a NuGet package (a feature [introduced in .NET 5])

- your scripts _**must**_ reference the file path to `Fornax.Seo.dll` on disk, like so:

	```fsharp
	// loaders/globalloader.fsx

	#r "../_lib/Fornax.Core.dll"
	#r "../_lib/Fornax.Seo.dll"
	```

**Note**

The `fornax new` command is [currently][no-pack-ref] the _**only**_ practical way to make `Fornax.Core.dll` available for reference by file path

> **Warning**
> `fornax new` will raise an unhandled exception if run inside an existing project

To keep `Fornax.Core.dll` out of version control, use MSBuild to copy all referenced assemblies to a local folder inside your project, as in [this example][heredocs.fsproj]:

1. Create a `*.fsproj` file at the root of your project

2. Reference a [compatible version](#compatibility) of the package, e.g.:

	```xml
	<Project Sdk="Microsoft.NET.Sdk">
	  <!-- -->
	  <ItemGroup>
	    <PackageReference Include="Fornax.Seo" Version="1.0.0" />
	    <PackageReference Include="Markdig" Version="0.24.0" />
	  </ItemGroup>
	</Project>
	```

3. Make sure the [`CopyLocalLockFileAssemblies`] property is set to `true`:

	```xml
	<Project Sdk="Microsoft.NET.Sdk">
	  <!-- -->
	  <PropertyGroup>
	    <!-- -->
	    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
	  </PropertyGroup>
	</Project>
	```

4. When you run `dotnet build`, all referenced assemblies will appear in the [$(OutputPath)] directory.
   For example, running

	```
	dotnet build -o _lib
	```

	will populate `_lib` like so:

	```
	├── FSharp.Core.dll
	├── FSharp.Data.DesignTime.dll
	├── FSharp.Data.dll
	├── Fornax.Core.dll
	├── Fornax.Seo.dll
	├── Markdig.dll
	├── Newtonsoft.Json.dll
	├──  . . .
	└──  . . .
	```

**Important**
- The [$(OutputPath)] directory should be wherever fornax will look for assemblies
- Make sure fornax is ignoring build artifacts, like the `obj` and `bin` directories, e.g.

	```fsharp
	// config.fsx
	let staticPredicate (projectRoot: string, page: string) =
	    let ext = Path.GetExtension page
	    if page.Contains "_public" ||
	       page.Contains "bin" || // <-- important
	       page.Contains "obj" || // <-- important
	       //
	       ext = ".fsx"
	    then
		false
	    else
		true
	```

## What version of Fornax.Seo do I need ? <a id="compatibility"></a>

That depends on your Fornax version and how you intend to reference the package assemblies.
The following is a general guide.

| Assembly reference mode |  Supported versions   |                       |
| ----------------------: | :-------------------: | :-------------------: |
|                         |        Fornax         |      Fornax.Seo       |
|                         |                       |                       |
| `#r "nuget:"`           |      >= 0.14.0        |          *            |
| DLL file path           | 0.13.1 &#x2013; 0.14.1|        1.0.0          |

---
**Notes**
* Fornax.Seo 1.0.0 was the last version to support assembly file path referencing
* Fornax versions earlier than 0.13.1 have not been tested for compatibility


[the README]: https://github.com/rdipardo/Fornax.Seo#usage-example
[Fornax 0.14.2]: https://github.com/ionide/Fornax/releases/tag/v0.14.2
[introduced in .NET 5]: https://docs.microsoft.com/en-us/dotnet/fsharp/whats-new/fsharp-50#package-references-in-f-scripts
[no-pack-ref]: https://github.com/ionide/Fornax/issues/70#issuecomment-633704876
[$(OutputPath)]: https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-properties?view=vs-2022
[`CopyLocalLockFileAssemblies`]: https://docs.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#copylocallockfileassemblies
[heredocs.fsproj]: https://github.com/rdipardo/rdipardo.github.io/blob/2607e17e2539d4032b280d865fe4c205e7474ad6/heredocs.fsproj#L12

