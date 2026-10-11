[Українська](CSharp-Directive-Reference) · [Русский](RU-CSharp-Directive-Reference) · [English](EN-CSharp-Directive-Reference) · [Deutsch](DE-CSharp-Directive-Reference) · [Français](FR-CSharp-Directive-Reference) · [Italiano](IT-CSharp-Directive-Reference) · [Español](ES-CSharp-Directive-Reference) · [繁體中文](ZH-TW-CSharp-Directive-Reference) · [日本語](JA-CSharp-Directive-Reference) · [한국어](KO-CSharp-Directive-Reference)

# Anschluss der Baugruppe an .csx

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Die Skriptdirektive fügt eine vorgefertigte verwaltete Assembly für die Skriptkompilierung hinzu. Die Bibliothek muss im angegebenen Pfad vorhanden sein.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.csx)

Speichern Sie dieses Beispiel separat als `Example.csx`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.csx`:

```csharp
#r "Library.dll"
UO.Print(Demo.Number.Value.ToString());
```

`Library.cs`:

```csharp
// PROJECT-EXAMPLE
namespace Demo; public static class Number { public static int Value => 7; }
```

`Library.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework><EnableDefaultCompileItems>false</EnableDefaultCompileItems></PropertyGroup><ItemGroup><Compile Include="Library.cs" /></ItemGroup></Project>
```

```powershell
dotnet build Library.csproj -o .
```

Ergebnis:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#r "path/Library.dll"
```

Speichern Sie zunächst die aufgelisteten Bibliotheksdateien und führen Sie einen Dotnet-Build dafür aus .csproj. #r Pfade werden für Debug/net10.0 angegeben. Für NuGet oder eine Reihe von Abhängigkeiten ist es bequemer, das Szenario .csproj sofort mit PackageReference zu verwenden.

## Bibliothek mathematischer Funktionen

```csharp
#r "ApiLibrary/bin/Debug/net10.0/ApiLibrary.dll"
UO.Print(Demo.Tools.Double(4).ToString());
```

Datei `ApiLibrary/ApiLibrary.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Datei `ApiLibrary/Tools.cs`:

```csharp
namespace Demo; public static class Tools { public static int Double(int value) => value * 2; }
```

## Bibliothek eigener Modelle

```csharp
#r "Models/bin/Debug/net10.0/Models.dll"
Demo.Point point = new(2, 3);
UO.Print((point.X + point.Y).ToString());
```

Datei `Models/Models.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Datei `Models/Point.cs`:

```csharp
namespace Demo; public readonly record struct Point(int X, int Y);
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
