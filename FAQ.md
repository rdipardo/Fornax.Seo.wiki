## How do I reference Fornax.Seo from an F# script? <a id="faq"></a>

### Fornax 0.15.1 and later

Simply follow the example in [the README]

### Earlier versions

#### Using [`paket`](https://fsprojects.github.io/Paket)

Add the Fornax.Seo NuGet package to your `paket.dependencies` file.
Make sure the `generate_load_scripts` option is set to `true`, e.g.

~~~ini
# paket.dependencies

source https://api.nuget.org/v3/index.json
framework: net6.0, netstandard2.0, netstandard2.1
generate_load_scripts: true
storage: none

# . . .
nuget Fornax.Seo
nuget Markdig
#  . . .
~~~

Run `dotnet paket install`, then load the `Fornax.Seo.fsx` [helper script] to expose the `Fornax.Seo` namespace, e.g.

~~~fsharp
// loaders/globalloader.fsx
#load @"../.paket/load/net6.0/Fornax.Seo.fsx"

open Fornax.Seo
// . . .
~~~

**Note**

Installing Fornax.Seo 1.2.0 or later will *also* generate a `Fornax.Core.fsx` load script.
This is *not* the case with versions of Fornax.Seo *before* 1.2.0.


#### Using NuGet package references (.NET 5+)

Fornax 0.14.0 and later supports [NuGet package references][introduced in .NET 5], e.g.

~~~fsharp
// loaders/globalloader.fsx
#r "nuget: Fornax.Seo"

open Fornax.Seo
// . . .
~~~


#### Using MSBuild (__*DEPRECATED*__)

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

> **Warning**
> `fornax new` will raise an unhandled exception if run inside an existing project

To keep `Fornax.Core.dll` out of version control, use MSBuild to copy all referenced assemblies to a local folder inside your project, like so:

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

## What version of Fornax.Seo do I need? <a id="compatibility"></a>

That depends on your Fornax version and how you intend to reference the package assemblies.
The following is a general guide.

<table>
<thead>
  <tr>
    <th>Assembly reference mode</th>
    <th colspan="2">Supported versions</th>
  </tr>
  <tr>
    <th></th>
    <th>Fornax</th>
    <th>Fornax.Seo</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td><pre>#load ".paket/load/$(TFM)/Fornax.Seo.fsx"</pre></td>
    <td align="center">*</td>
    <td align="center">*</td>
  </tr>
  <tr>
    <td><pre>#r "nuget: Fornax.Seo"</pre></td>
    <td align="center">>= 0.14.0</td>
    <td align="center">*</td>
  </tr>
  <tr>
    <td><pre>#r "local/file/path/to/Fornax.Seo.dll"</pre></td>
    <td align="center">0.13.1 &#x2013; 0.14.1</td>
    <td align="center">1.0.0</td>
  </tr>
</tbody>
</table>

---
**Notes**
* Fornax.Seo 1.0.0 was the last version to support assembly file path referencing
* Fornax versions earlier than 0.13.1 have not been tested for compatibility


[the README]: https://github.com/rdipardo/Fornax.Seo#usage-example
[helper script]: https://fsprojects.github.io/Paket/paket-generate-load-scripts.html
[Fornax 0.14.2]: https://github.com/ionide/Fornax/releases/tag/v0.14.2
[introduced in .NET 5]: https://docs.microsoft.com/en-us/dotnet/fsharp/whats-new/fsharp-50#package-references-in-f-scripts
[$(OutputPath)]: https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-properties?view=vs-2022
[`CopyLocalLockFileAssemblies`]: https://docs.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#copylocallockfileassemblies
