[Українська](CSharp-Keyword-continue) · [Русский](RU-CSharp-Keyword-continue) · [English](EN-CSharp-Keyword-continue) · [Deutsch](DE-CSharp-Keyword-continue) · [Français](FR-CSharp-Keyword-continue) · [Italiano](IT-CSharp-Keyword-continue) · [Español](ES-CSharp-Keyword-continue) · [繁體中文](ZH-TW-CSharp-Keyword-continue) · [日本語](JA-CSharp-Keyword-continue) · [한국어](KO-CSharp-Keyword-continue)

# C#: `continue`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

跳過當前迭代的其餘部分並移至下一個迭代。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
{
    if (i == 1) continue;
    System.Console.WriteLine(i);
}
```

結果:

```text
0
2
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
continue;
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
        for (int i = 0; i < 6; i++) { if (i % 2 == 0) continue; Console.WriteLine(i); }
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
        foreach (string name in new[] { "", "ore", " " }) { if (string.IsNullOrWhiteSpace(name)) continue; Console.WriteLine(name); }
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-continue-statement)。
