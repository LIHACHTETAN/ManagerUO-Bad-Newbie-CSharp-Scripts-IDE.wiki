[Українська](CSharp-Keyword-required) · [Русский](RU-CSharp-Keyword-required) · [English](EN-CSharp-Keyword-required) · [Deutsch](DE-CSharp-Keyword-required) · [Français](FR-CSharp-Keyword-required) · [Italiano](IT-CSharp-Keyword-required) · [Español](ES-CSharp-Keyword-required) · [繁體中文](ZH-TW-CSharp-Keyword-required) · [日本語](JA-CSharp-Keyword-required) · [한국어](KO-CSharp-Keyword-required)

# C#: `required`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

要求在初始化期間呼叫該成員，除非建構函式被標記為SetsRequiredMembers。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item { Name = "Ore" };
System.Console.WriteLine(item.Name);
class Item { public required string Name { get; init; } }
```

結果:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
public required string Name { get; init; }
```

## 例1：基本形式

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
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
```

## 例2：另一種實用形式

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
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required)。
