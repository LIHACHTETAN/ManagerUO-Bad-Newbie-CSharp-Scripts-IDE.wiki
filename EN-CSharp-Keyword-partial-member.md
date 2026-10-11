[Українська](CSharp-Keyword-partial-member) · [Русский](RU-CSharp-Keyword-partial-member) · [English](EN-CSharp-Keyword-partial-member) · [Deutsch](DE-CSharp-Keyword-partial-member) · [Français](FR-CSharp-Keyword-partial-member) · [Italiano](IT-CSharp-Keyword-partial-member) · [Español](ES-CSharp-Keyword-partial-member) · [繁體中文](ZH-TW-CSharp-Keyword-partial-member) · [日本語](JA-CSharp-Keyword-partial-member) · [한국어](KO-CSharp-Keyword-partial-member)

# C#: `partial` is a partial term

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Separates a member declaration from its implementation within a partial type. Public partial methods and partial properties require a matching implementation. Partial properties are supported from C# 13; the project compiles all parts together.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Read());
partial class Item { public partial int Read(); }
partial class Item { public partial int Read() => 7; }
```

Result:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public partial string Format(string name, int count);
public partial string Name { get; set; }
```

## Declaration and implementation of the public partial method

File `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>

</Project>
```

File `Program.cs`:

```csharp
using System;
internal static class Program
{
    public static void Main()
    {
        var formatter = new Formatter();
        Console.WriteLine(formatter.Format("Bandages", 15));
    }
}
```

File `Formatter.Contract.cs`:

```csharp
public partial class Formatter
{
    public partial string Format(string name, int count);
}
```

File `Formatter.Implementation.cs`:

```csharp
public partial class Formatter
{
    public partial string Format(string name, int count) => $"{name}: {count}";
}
```

Result:

```text
Bandages: 15
```

## Partial property with assignment validation

File `Example.csproj`:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <LangVersion>14.0</LangVersion>
    <Nullable>enable</Nullable>
    
  </PropertyGroup>

</Project>
```

File `Program.cs`:

```csharp
using System;
internal static class Program
{
    public static void Main()
    {
        var settings = new Settings { Name = "  Traveller  " };
        Console.WriteLine($"[{settings.Name}]");
    }
}
```

File `Settings.Contract.cs`:

```csharp
public partial class Settings
{
    public partial string Name { get; set; }
}
```

File `Settings.Implementation.cs`:

```csharp
public partial class Settings
{
    private string name = "";
    public partial string Name
    {
        get => name;
        set => name = value.Trim();
    }
}
```

Result:

```text
[Traveller]
```

## Example 3

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Counter value = new(5);
        Console.WriteLine(value.Value);
    }
}
public partial class Counter { public int Value { get; } public partial Counter(int value); }
public partial class Counter { public partial Counter(int value) { Value = value; } }
```

## Example 4

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Signal value = new();
        value.Fired += () => Console.WriteLine("Fired");
        value.Fire();
    }
}
public partial class Signal { public partial event Action Fired; }
public partial class Signal { private Action? handlers; public partial event Action Fired { add { handlers += value; } remove { handlers -= value; } } public void Fire() { handlers?.Invoke(); } }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-member).
