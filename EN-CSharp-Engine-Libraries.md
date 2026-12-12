[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# C# engine libraries

[C# namespaces](EN-CSharp-Using-Index)

Scripts run on .NET 10. The process requesting compilation determines which assemblies are available. The standalone client, background session, and offline editor may expose different sets of references.

Use the public `UO.*` API in `ClassicUO.CSharp.dll` for game actions. The offline editor can check syntax and types. Game actions require an active session. `InjectionScript.dll` contains the `InjectionScript.Runtime` compatibility layer.

- [`UO` game commands](EN-Runtime-API-Alphabetical-Index)
- [Assemblies and NuGet](EN-CSharp-Libraries-NuGet)

The engine automatically imports these namespaces in `.csx` scripts.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` makes names available from assemblies that are already referenced. For an additional DLL, use `#r` where the host supports it or add a reference in the `.csproj` file. `System.Globalization` and `System.Text.RegularExpressions` usually only require a `using` directive.

## Standard library example

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Prints `123` in script output.

## Internal assemblies in the distribution

`cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll`, and `ClassicUO.Utility.dll` belong to the client and engine. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll`, and `ClassicUO.SessionTools.dll` support Manager, background sessions, and the editor. Internal types may change between builds.

## Library references

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
