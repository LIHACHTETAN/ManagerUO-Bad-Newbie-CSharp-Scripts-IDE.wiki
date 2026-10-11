[Українська](CSharp-Keyword-while) · [Русский](RU-CSharp-Keyword-while) · [English](EN-CSharp-Keyword-while) · [Deutsch](DE-CSharp-Keyword-while) · [Français](FR-CSharp-Keyword-while) · [Italiano](IT-CSharp-Keyword-while) · [Español](ES-CSharp-Keyword-while) · [繁體中文](ZH-TW-CSharp-Keyword-while) · [日本語](JA-CSharp-Keyword-while) · [한국어](KO-CSharp-Keyword-while)

# C#: `while`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

各反復の前に条件をチェックするため、本体が一度だけ実行されない可能性があります。

## 構文

```csharp
while (condition) { ... }
```

## 例 1: 基本形式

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
        int count = 0;
        while (count < 3) { Console.WriteLine(count); count++; }
    }
}
```

## 例 2: 別の実用的な形式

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
        Queue<string> queue = new(["A", "B"]);
        while (queue.TryDequeue(out string? value)) Console.WriteLine(value);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-while-statement)。
