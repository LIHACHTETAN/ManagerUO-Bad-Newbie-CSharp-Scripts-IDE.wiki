[Українська](CSharp-Keyword-with) · [Русский](RU-CSharp-Keyword-with) · [English](EN-CSharp-Keyword-with) · [Deutsch](DE-CSharp-Keyword-with) · [Français](FR-CSharp-Keyword-with) · [Italiano](IT-CSharp-Keyword-with) · [Español](ES-CSharp-Keyword-with) · [繁體中文](ZH-TW-CSharp-Keyword-with) · [日本語](JA-CSharp-Keyword-with) · [한국어](KO-CSharp-Keyword-with)

# C#: `with`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

建立記錄、結構或匿名物件的修改副本。嵌入的連結是表面複製的。

## 句法

```csharp
var changed = original with { Member = value };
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
        Person first = new("Archer", 2);
        Person next = first with { Level = 3 };
        Console.WriteLine($"{first.Level}:{next.Level}");
    }
}
public record Person(string Name, int Level);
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
        var first = new { Name = "Ore", Count = 5 };
        var next = first with { Count = 8 };
        Console.WriteLine($"{first.Count}:{next.Count}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/with)。
