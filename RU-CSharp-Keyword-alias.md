[Українська](CSharp-Keyword-alias) · [Русский](RU-CSharp-Keyword-alias) · [English](EN-CSharp-Keyword-alias) · [Deutsch](DE-CSharp-Keyword-alias) · [Français](FR-CSharp-Keyword-alias) · [Italiano](IT-CSharp-Keyword-alias) · [Español](ES-CSharp-Keyword-alias) · [繁體中文](ZH-TW-CSharp-Keyword-alias) · [日本語](JA-CSharp-Keyword-alias) · [한국어](KO-CSharp-Keyword-alias)

# C#: `alias`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Псевдоним внешнего сборника добавляет отдельное корневое пространство имен. Он позволяет различать одинаковые полные названия типов из разных сборников. Aliases задается для ссылки в проекте; в коде псевдоним объявляют через extern alias и используют с оператором ::.

## Синтаксис

```csharp
extern alias Legacy;
using OldLabel = Legacy::Shared.Label;
```

## Обращение в локальную библиотеку через псевдоним

Файл `Example.csproj`:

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

Файл `Program.cs`:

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

Файл `Dependency/Dependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Файл `Dependency/Label.cs`:

```csharp
namespace Shared;
public sealed class Label(string text)
{
    public string Text { get; } = text;
}
```

Результат:

```text
Local library
```

## Две библиотеки с одинаковым полным названием типа

Файл `Example.csproj`:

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

Файл `Program.cs`:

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

Файл `LegacyDependency/LegacyDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Файл `LegacyDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 2; }
```

Файл `ModernDependency/ModernDependency.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk"><PropertyGroup><TargetFramework>net10.0</TargetFramework></PropertyGroup></Project>
```

Файл `ModernDependency/Counter.cs`:

```csharp
namespace Shared;
public static class Counter { public static int Scale(int value) => value * 3; }
```

Результат:

```text
Old: 10
New: 15
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern-alias).
