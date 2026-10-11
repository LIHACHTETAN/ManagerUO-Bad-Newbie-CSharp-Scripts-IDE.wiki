[Українська](CSharp-Keyword-alias) · [Русский](RU-CSharp-Keyword-alias) · [English](EN-CSharp-Keyword-alias) · [Deutsch](DE-CSharp-Keyword-alias) · [Français](FR-CSharp-Keyword-alias) · [Italiano](IT-CSharp-Keyword-alias) · [Español](ES-CSharp-Keyword-alias) · [繁體中文](ZH-TW-CSharp-Keyword-alias) · [日本語](JA-CSharp-Keyword-alias) · [한국어](KO-CSharp-Keyword-alias)

# C#: `alias`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Ein externer Assembly-Alias ​​fügt einen separaten Root-Namespace hinzu. Damit können Sie zwischen identischen vollqualifizierten Typnamen aus verschiedenen Assemblys unterscheiden. Aliase werden für Referenzen im Projekt angegeben; Im Code wird der Alias ​​über einen externen Alias ​​deklariert und mit dem Operator :: verwendet.

## Syntax

```csharp
extern alias Legacy;
using OldLabel = Legacy::Shared.Label;
```

## Zugriff auf eine lokale Bibliothek über einen Alias

Datei `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>
  <ItemGroup>
    <Compile Remove="Dependency/**/*.cs" />
    <ProjectReference Include="Dependency/Dependency.csproj"><Aliases>Legacy</Aliases></ProjectReference>
  </ItemGroup>
</Project>
```

Datei `Program.cs`:

```csharp
extern alias Legacy;
using System;

internal static class Program
{
    public static void Main()
    {
        var label = new Legacy::Shared.Label("Local library");
        Console.WriteLine(label.Text);
    }
}
```

Datei `Dependency/Dependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Datei `Dependency/Label.cs`:

```csharp
namespace Shared;
public sealed class Label(string text)
{
    public string Text { get; } = text;
}
```

Ergebnis:

```text
Local library
```

## Zwei Bibliotheken mit demselben vollqualifizierten Typnamen

Datei `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>
  <ItemGroup>
    <Compile Remove="LegacyDependency/**/*.cs;ModernDependency/**/*.cs" />
    <ProjectReference Include="LegacyDependency/LegacyDependency.csproj"><Aliases>OldApi</Aliases></ProjectReference>
    <ProjectReference Include="ModernDependency/ModernDependency.csproj"><Aliases>NewApi</Aliases></ProjectReference>
  </ItemGroup>
</Project>
```

Datei `Program.cs`:

```csharp
extern alias OldApi;
extern alias NewApi;
using System;
using OldCounter = OldApi::Shared.Counter;
using NewCounter = NewApi::Shared.Counter;

internal static class Program
{
    public static void Main()
    {
        Console.WriteLine($"Old: {OldCounter.Scale(5)}");
        Console.WriteLine($"New: {NewCounter.Scale(5)}");
    }
}
```

Datei `LegacyDependency/LegacyDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Datei `LegacyDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 2; }
```

Datei `ModernDependency/ModernDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Datei `ModernDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 3; }
```

Ergebnis:

```text
Old: 10
New: 15
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern-alias).
