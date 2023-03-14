## Running 'fornax build' emits this error message . . .

### "Couldn't find or load config"

1. Try [upgrading fornax]. Versions 0.14.0 and later will give more detailed error messages

2. Make sure that `config.fsx` wasn't deleted from the root of the project directory

3. Check for a missing assembly inside the project's `_lib` folder. See [this related issue] for additional hints


### "Could not load file or assembly 'Fornax.Core, Version=x.y.z.α, Culture=neutral, PublicKeyToken=null'"

1. Install Fornax.Seo with `paket`, as demonstrated [here](https://github.com/rdipardo/Fornax.Seo#usage-example)

2. Reference the Fornax.Seo NuGet package, as demonstrated [here](https://github.com/rdipardo/Fornax.Seo/wiki/FAQ#using-nuget-package-references-net-5)


## Fornax.Core.dll is overwritten by 'dotnet build'

When building a .NET project that references the Fornax.Seo package, a copy of __*all*__ transitive dependencies end up in the [$(OutputPath)] directory when the [`CopyLocalLockFileAssemblies`] property is set to `true`.

In general, you should __*avoid using MSBuild*__ to manage your Fornax project's dependencies. There are better [alternative methods] available.



[upgrading fornax]: https://www.nuget.org/packages/Fornax/
[this related issue]: https://github.com/fsharp/fssf-website/issues/3#issue-637450862
[$(OutputPath)]: https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-properties?view=vs-2022
[`CopyLocalLockFileAssemblies`]: https://docs.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#copylocallockfileassemblies
[alternative methods]: https://github.com/rdipardo/Fornax.Seo/wiki/FAQ#faq
