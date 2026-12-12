[Українська](CSharp-Engine-Libraries) · [Русский](RU-CSharp-Engine-Libraries) · [English](EN-CSharp-Engine-Libraries) · [Deutsch](DE-CSharp-Engine-Libraries) · [Français](FR-CSharp-Engine-Libraries) · [Italiano](IT-CSharp-Engine-Libraries) · [Español](ES-CSharp-Engine-Libraries) · [繁體中文](ZH-TW-CSharp-Engine-Libraries) · [日本語](JA-CSharp-Engine-Libraries) · [한국어](KO-CSharp-Engine-Libraries)

# Bibliotheken der C#-Engine

[C#-Namespaces](DE-CSharp-Using-Index)

Skripte werden mit .NET 10 ausgeführt. Welche Assemblys verfügbar sind, hängt vom Prozess ab, der die Kompilierung anfordert. Eigenständiger Client, Hintergrundsitzung und Offline-Editor können unterschiedliche Verweise bereitstellen.

Verwenden Sie für Spielaktionen die öffentliche API `UO.*` aus `ClassicUO.CSharp.dll`. Der Offline-Editor kann Syntax und Typen prüfen. Spielaktionen benötigen eine aktive Sitzung. `InjectionScript.dll` enthält die Kompatibilitätsschicht `InjectionScript.Runtime`.

- [`UO`-Spielbefehle](DE-Runtime-API-Alphabetical-Index)
- [Assemblys und NuGet](DE-CSharp-Libraries-NuGet)

In `.csx`-Skripten importiert die Engine diese Namespaces automatisch.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
```

`using` macht Namen aus bereits referenzierten Assemblys verfügbar. Eine zusätzliche DLL können Sie mit `#r` einbinden, wenn der Host es unterstützt, oder als Verweis in `.csproj` hinzufügen. Für `System.Globalization` und `System.Text.RegularExpressions` genügt normalerweise eine `using`-Direktive.

## Beispiel mit der Standardbibliothek

```csharp
using System.Globalization;
using System.Text.RegularExpressions;

int amount = int.Parse(Regex.Match("ore: 123", @"\d+").Value, CultureInfo.InvariantCulture);
UO.Print(amount.ToString(CultureInfo.InvariantCulture));
```

Gibt `123` in der Skriptausgabe aus.

## Interne Assemblys der Distribution

`cuo.dll`, `cuoapi.dll`, `ClassicUO.Assets.dll`, `ClassicUO.IO.dll`, `ClassicUO.Renderer.dll` und `ClassicUO.Utility.dll` gehören zu Client und Engine. `ClassicUO.Manager.Core.dll`, `ClassicUO.SessionHost.dll` und `ClassicUO.SessionTools.dll` unterstützen Manager, Hintergrundsitzungen und Editor. Interne Typen können sich zwischen Versionen ändern.

## Bibliotheksreferenzen

- [.NET 10 · Microsoft Learn](https://learn.microsoft.com/dotnet/api/?view=net-10.0)
- [FNA · Microsoft.Xna.Framework](https://fna-xna.github.io/)
- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
