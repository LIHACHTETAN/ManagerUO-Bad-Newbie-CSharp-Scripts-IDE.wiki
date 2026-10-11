[Українська](CSharp-Directive-Reference) · [Русский](RU-CSharp-Directive-Reference) · [English](EN-CSharp-Directive-Reference) · [Deutsch](DE-CSharp-Directive-Reference) · [Français](FR-CSharp-Directive-Reference) · [Italiano](IT-CSharp-Directive-Reference) · [Español](ES-CSharp-Directive-Reference) · [繁體中文](ZH-TW-CSharp-Directive-Reference) · [日本語](JA-CSharp-Directive-Reference) · [한국어](KO-CSharp-Directive-Reference)

# Conectando el conjunto a .csx

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

La directiva script agrega un ensamblado administrado listo para usar para la compilación de scripts. La biblioteca debe existir en la ruta especificada.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.csx)

Guarde este ejemplo por separado como `Example.csx`. Ejecútelo independientemente de los demás ejemplos de esta página.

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

Resultado:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
#r "path/Library.dll"
```

Primero, guarde los archivos de la biblioteca enumerados y ejecute una compilación dotnet para ellos .csproj. Se proporcionan #r rutas para Debug/net10.0. Para NuGet o un conjunto de dependencias, es más conveniente utilizar inmediatamente el escenario .csproj con PackageReference.

## Biblioteca de funciones matemáticas.

```csharp
#r "ApiLibrary/bin/Debug/net10.0/ApiLibrary.dll"
UO.Print(Demo.Tools.Double(4).ToString());
```

Archivo `ApiLibrary/ApiLibrary.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Archivo `ApiLibrary/Tools.cs`:

```csharp
namespace Demo; public static class Tools { public static int Double(int value) => value * 2; }
```

## Biblioteca de modelos propios

```csharp
#r "Models/bin/Debug/net10.0/Models.dll"
Demo.Point point = new(2, 3);
UO.Print((point.X + point.Y).ToString());
```

Archivo `Models/Models.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Archivo `Models/Point.cs`:

```csharp
namespace Demo; public readonly record struct Point(int X, int Y);
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
