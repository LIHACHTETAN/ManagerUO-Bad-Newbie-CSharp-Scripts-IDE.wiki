[Українська](CSharp-Libraries-NuGet) · [Русский](RU-CSharp-Libraries-NuGet) · [English](EN-CSharp-Libraries-NuGet) · [Deutsch](DE-CSharp-Libraries-NuGet) · [Français](FR-CSharp-Libraries-NuGet) · [Italiano](IT-CSharp-Libraries-NuGet) · [Español](ES-CSharp-Libraries-NuGet) · [繁體中文](ZH-TW-CSharp-Libraries-NuGet) · [日本語](JA-CSharp-Libraries-NuGet) · [한국어](KO-CSharp-Libraries-NuGet)

# Libraries, projects and NuGet

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

Library `.dll` contains compiled types. A regular `.csproj` can reference another project, a local library, or a NuGet package. `using` connects the names but does not add the missing assembly; The dependency must be available to the compiler at startup.

```xml
<ItemGroup>
  <ProjectReference Include="../Shared/Shared.csproj" />
  <Reference Include="LocalLibrary">
    <HintPath>lib/LocalLibrary.dll</HintPath>
  </Reference>
</ItemGroup>
```

In a standard project, the NuGet dependency is declared as `PackageReference` with the version selected. `dotnet restore` restores packages, `dotnet build` compiles the project. To work with `.csproj` you need SDK; regular runtime and SDK solve different problems.

For the `.csx` script, there are `#r` directives for the assembly reference and `#load` for the source script if configured by the host. The connection method for the game API and the user project input point are described separately in the IDE templates. Do not create a second independent game session object inside the library.

Official documentation: [Libraries, Projects and NuGet - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).
