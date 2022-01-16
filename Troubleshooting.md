## Running 'fornax build' emits this error message . . .

### "Couldn't find or load config"

1. Try [upgrading fornax]. Versions 0.14.0 and later will give more detailed error messages

2. Make sure that `config.fsx` wasn't deleted from the root of the project directory

3. Check for a missing assembly inside the project's `_lib` folder. See [this related issue] for additional hints


### "Could not load file or assembly 'Fornax.Core, Version=x.y.z.α, Culture=neutral, PublicKeyToken=null'"

1. Reference the Fornax.Seo NuGet package, as demonstrated [here](https://github.com/rdipardo/Fornax.Seo#usage-example)


## Fornax.Core.dll is overwritten by 'dotnet build'

To be usable outside your local project directory, Fornax.Seo bundles its own copy of the Fornax.Core assembly.
When building a .NET project that references the package, the bundled copy will end up in the [$(OutputPath)] directory when the [`CopyLocalLockFileAssemblies`] property is set to `true`.

Prior to Fornax.Seo 1.0.0, the bundled copy's `FileVersion` property was not configured at compile time.
An unversioned assembly may not be problem if you build the fornax tool [from source].
However, release versions will refuse to load it, and the missing assembly will crash the build.

Currently, only Fornax.Seo 1.0.0 bundles [a compatible version][compatibility] of `Fornax.Core.dll`.


[upgrading fornax]: https://www.nuget.org/packages/Fornax/
[this related issue]: https://github.com/fsharp/fssf-website/issues/3#issue-637450862
[$(OutputPath)]: https://docs.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-properties?view=vs-2022
[`CopyLocalLockFileAssemblies`]: https://docs.microsoft.com/en-us/dotnet/core/project-sdk/msbuild-props#copylocallockfileassemblies
[from source]: https://github.com/ionide/Fornax#build-process
[compatibility]: https://github.com/rdipardo/Fornax.Seo/wiki/FAQ#compatibility
