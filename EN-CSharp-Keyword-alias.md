[Українська](CSharp-Keyword-alias) · [Русский](RU-CSharp-Keyword-alias) · [English](EN-CSharp-Keyword-alias) · [Deutsch](DE-CSharp-Keyword-alias) · [Français](FR-CSharp-Keyword-alias) · [Italiano](IT-CSharp-Keyword-alias) · [Español](ES-CSharp-Keyword-alias) · [繁體中文](ZH-TW-CSharp-Keyword-alias) · [日本語](JA-CSharp-Keyword-alias) · [한국어](KO-CSharp-Keyword-alias)

# C#: `alias`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

An external assembly alias adds a separate root namespace. It allows you to distinguish between identical fully qualified type names from different assemblies. Aliases are specified for reference in the project; in the code, the alias is declared via extern alias and used with the :: operator.

## Syntax

```csharp
extern alias Legacy;
using OldLabel = Legacy::Shared.Label;
```

## Accessing a local library via an alias

File `Example.csproj`:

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

File `Program.cs`:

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

File `Dependency/Dependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

File `Dependency/Label.cs`:

```csharp
namespace Shared;
public sealed class Label(string text)
{
    public string Text { get; } = text;
}
```

Result:

```text
Local library
```

## Two libraries with the same fully qualified type name

File `Example.csproj`:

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

File `Program.cs`:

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

File `LegacyDependency/LegacyDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

File `LegacyDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 2; }
```

File `ModernDependency/ModernDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

File `ModernDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 3; }
```

Result:

```text
Old: 10
New: 15
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern-alias).
