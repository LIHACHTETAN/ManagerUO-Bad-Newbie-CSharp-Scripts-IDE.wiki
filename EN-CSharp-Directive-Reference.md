[Українська](CSharp-Directive-Reference) · [Русский](RU-CSharp-Directive-Reference) · [English](EN-CSharp-Directive-Reference) · [Deutsch](DE-CSharp-Directive-Reference) · [Français](FR-CSharp-Directive-Reference) · [Italiano](IT-CSharp-Directive-Reference) · [Español](ES-CSharp-Directive-Reference) · [繁體中文](ZH-TW-CSharp-Directive-Reference) · [日本語](JA-CSharp-Directive-Reference) · [한국어](KO-CSharp-Directive-Reference)

# Connecting the assembly to .csx

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

The script directive adds a ready-made managed assembly for script compilation. The library must exist in the specified path.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.csx)

Save this example separately as `Example.csx`. Run it independently of the other examples on this page.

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

Result:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#r "path/Library.dll"
```

First, save the library files listed and run a dotnet build for it .csproj. #r paths are given for Debug/net10.0. For NuGet or a set of dependencies, it is more convenient to immediately use the scenario .csproj with PackageReference.

## Library of mathematical functions

```csharp
#r "ApiLibrary/bin/Debug/net10.0/ApiLibrary.dll"
UO.Print(Demo.Tools.Double(4).ToString());
```

File `ApiLibrary/ApiLibrary.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

File `ApiLibrary/Tools.cs`:

```csharp
namespace Demo; public static class Tools { public static int Double(int value) => value * 2; }
```

## Library of own models

```csharp
#r "Models/bin/Debug/net10.0/Models.dll"
Demo.Point point = new(2, 3);
UO.Print((point.X + point.Y).ToString());
```

File `Models/Models.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

File `Models/Point.cs`:

```csharp
namespace Demo; public readonly record struct Point(int X, int Y);
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
