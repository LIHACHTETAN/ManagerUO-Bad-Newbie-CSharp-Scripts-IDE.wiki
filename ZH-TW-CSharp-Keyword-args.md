[Українська](CSharp-Keyword-args) · [Русский](RU-CSharp-Keyword-args) · [English](EN-CSharp-Keyword-args) · [Deutsch](DE-CSharp-Keyword-args) · [Français](FR-CSharp-Keyword-args) · [Italiano](IT-CSharp-Keyword-args) · [Español](ES-CSharp-Keyword-args) · [繁體中文](ZH-TW-CSharp-Keyword-args) · [日本語](JA-CSharp-Keyword-args) · [한국어](KO-CSharp-Keyword-args)

# C#: `args`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

頂層程式的隱式string[]參數。在常規 Main 中，這樣的參數名稱是一種約定，而不是必需的單字。

## 句法

```csharp
string[] args / top-level args
```

## 例1：基本形式

```csharp
using System; Console.WriteLine(args.Length > 0 ? args[0] : "No arguments");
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
        for (int i = 0; i < args.Length; i++) Console.WriteLine($"{i}:{args[i]}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/program-structure/top-level-statements#args)。
