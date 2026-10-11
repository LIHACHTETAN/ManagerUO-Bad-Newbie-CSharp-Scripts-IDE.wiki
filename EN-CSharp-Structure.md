[Українська](CSharp-Structure) · [Русский](RU-CSharp-Structure) · [English](EN-CSharp-Structure) · [Deutsch](DE-CSharp-Structure) · [Français](FR-CSharp-Structure) · [Italiano](IT-CSharp-Structure) · [Español](ES-CSharp-Structure) · [繁體中文](ZH-TW-CSharp-Structure) · [日本語](JA-CSharp-Structure) · [한국어](KO-CSharp-Structure)

# Program and script structure

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

A C#-program consists of type declarations, methods, expressions and operators. `using` connects the namespace; `namespace` organizes types; the class stores data and behavior. The method code is located inside `{ }`, regular statements end with `;`.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.csx)

Save this example separately as `Example.csx`. Run it independently of the other examples on this page.

`Example.csx`:

```csharp
UO.Print("Ready");
await WaitAsync(10);
UO.Print("Done");
```

Result:

```text
Ready
Done
```

### Simple example (Program.cs + Minimal.csproj)

Save this example separately as `Program.cs`. Run it independently of the other examples on this page.

`Program.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine("Ready");
```

`Minimal.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <EnableDefaultCompileItems>false</EnableDefaultCompileItems>
  </PropertyGroup>
  <ItemGroup><Compile Include="Program.cs" /></ItemGroup>
</Project>
```

```powershell
dotnet run --project Minimal.csproj
```

Result (Minimal.csproj):

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Simple scenario .csx

The embedded script receives `UO`, `Args`, `Cancellation` and `WaitAsync`. The statements are executed from top to bottom. Class `Program` is not needed.

```csharp
string message = "Script started";
UO.Print(message);
await WaitAsync(100);
UO.Print($"X={UO.GetX()}, Y={UO.GetY()}");
```

## Script with custom functions

Declaring a function does not execute it. Calling `ReportPosition()` executes its body.

```csharp
void ReportPosition()
{
    int x = UO.GetX();
    int y = UO.GetY();
    UO.Print($"Position: {x}, {y}");
}

ReportPosition();
await WaitAsync(100);
ReportPosition();
```

## Normal program .cs

In a typical project, the entry point is `Main` or top-level code. Namespaces, multiple files and custom libraries are designed as a standard C#-project.

```csharp
// PROJECT-EXAMPLE
using System;

namespace UserTools;

internal static class Program
{
    private static int Main(string[] args)
    {
        Console.WriteLine(args.Length > 0 ? args[0] : "Ready");
        return 0;
    }
}
```

## Project file

`.csproj` describes the target platform, sources, dependencies, and compilation options. `.cs` stores the code. `.csx` denotes a script for a scripted run. Changing the extension does not automatically change the structure or entry point of the program.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
  </PropertyGroup>
</Project>
```

Typical structure: `MyScript.csproj`, `Program.cs`, `Models/`, `Services/`. In a small scenario, one `.csx` is enough. In the gaming class, API is passed explicitly through a parameter or field; an arbitrary regular project does not receive a global `UO` by itself.

Official documentation: [Program and Script Structure - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/).

<!-- CSharp-ENTRY-START -->
In ordinary `.cs` or `.csproj` code, `Main` or top-level statements take precedence even when the assembly also contains `ICSharpScript`. Without an executable entry point, provide one public, non-abstract `ICSharpScript` class with a public parameterless constructor. Ordinary code accesses the game API through a supplied context or `CSharpScriptContext.Current`; it does not receive an undeclared global `UO` variable.
<!-- CSharp-ENTRY-END -->
