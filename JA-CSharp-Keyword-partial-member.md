[Українська](CSharp-Keyword-partial-member) · [Русский](RU-CSharp-Keyword-partial-member) · [English](EN-CSharp-Keyword-partial-member) · [Deutsch](DE-CSharp-Keyword-partial-member) · [Français](FR-CSharp-Keyword-partial-member) · [Italiano](IT-CSharp-Keyword-partial-member) · [Español](ES-CSharp-Keyword-partial-member) · [繁體中文](ZH-TW-CSharp-Keyword-partial-member) · [日本語](JA-CSharp-Keyword-partial-member) · [한국어](KO-CSharp-Keyword-partial-member)

# C#: `partial` は部分的な用語です

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

部分メンバーには、部分型内に別個の宣言と実装があります。指定されたパブリック メソッドとプロパティの実装は必須です。彼女の署名は広告と一致する必要があります。 C# 13 から始まる部分的なプロパティがサポートされています。プロジェクトはすべての部分をまとめてコンパイルします。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Read());
partial class Item { public partial int Read(); }
partial class Item { public partial int Read() => 7; }
```

結果:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
public partial string Format(string name, int count);
public partial string Name { get; set; }
```

## パブリック部分メソッドの宣言と実装

ファイル`Example.csproj`:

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

ファイル`Program.cs`:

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

ファイル`Formatter.Contract.cs`:

```csharp
public partial class Formatter
{
    public partial string Format(string name, int count);
}
```

ファイル`Formatter.Implementation.cs`:

```csharp
public partial class Formatter
{
    public partial string Format(string name, int count) => $"{name}: {count}";
}
```

結果：

```text
Bandages: 15
```

## 割り当て検証を含む部分プロパティ

ファイル`Example.csproj`:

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

ファイル`Program.cs`:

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

ファイル`Settings.Contract.cs`:

```csharp
public partial class Settings
{
    public partial string Name { get; set; }
}
```

ファイル`Settings.Implementation.cs`:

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

結果：

```text
[Traveller]
```

## 例 3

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

## 例 4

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

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/partial-member)。
