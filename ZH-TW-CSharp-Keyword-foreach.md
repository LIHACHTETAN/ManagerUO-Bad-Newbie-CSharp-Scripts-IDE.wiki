[Українська](CSharp-Keyword-foreach) · [Русский](RU-CSharp-Keyword-foreach) · [English](EN-CSharp-Keyword-foreach) · [Deutsch](DE-CSharp-Keyword-foreach) · [Français](FR-CSharp-Keyword-foreach) · [Italiano](IT-CSharp-Keyword-foreach) · [Español](ES-CSharp-Keyword-foreach) · [繁體中文](ZH-TW-CSharp-Keyword-foreach) · [日本語](JA-CSharp-Keyword-foreach) · [한국어](KO-CSharp-Keyword-foreach)

# C#: `foreach`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

迭代序列元素； wait foreach 讀取非同步序列。

## 句法

```csharp
foreach (var item in items) { ... }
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
        string[] names = ["ore", "wood"];
        foreach (string name in names) Console.WriteLine(name);
    }
}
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
        Dictionary<string, int> counts = new() { ["ore"] = 5, ["wood"] = 3 };
        foreach (var (name, count) in counts) Console.WriteLine($"{name}={count}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-foreach-statement)。
