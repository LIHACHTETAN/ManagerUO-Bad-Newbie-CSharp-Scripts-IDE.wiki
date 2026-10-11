[Українська](CSharp-Keyword-while) · [Русский](RU-CSharp-Keyword-while) · [English](EN-CSharp-Keyword-while) · [Deutsch](DE-CSharp-Keyword-while) · [Français](FR-CSharp-Keyword-while) · [Italiano](IT-CSharp-Keyword-while) · [Español](ES-CSharp-Keyword-while) · [繁體中文](ZH-TW-CSharp-Keyword-while) · [日本語](JA-CSharp-Keyword-while) · [한국어](KO-CSharp-Keyword-while)

# C#: `while`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

在每次迭代之前檢查條件，因此主體可能不會執行一次。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 0;
while (count < 2) System.Console.WriteLine(count++);
```

結果:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
while (condition) { ... }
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
        int count = 0;
        while (count < 3) { Console.WriteLine(count); count++; }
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
        Queue<string> queue = new(["A", "B"]);
        while (queue.TryDequeue(out string? value)) Console.WriteLine(value);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-while-statement)。
