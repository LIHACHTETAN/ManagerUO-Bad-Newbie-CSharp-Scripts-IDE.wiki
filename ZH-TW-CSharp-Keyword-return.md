[Українська](CSharp-Keyword-return) · [Русский](RU-CSharp-Keyword-return) · [English](EN-CSharp-Keyword-return) · [Deutsch](DE-CSharp-Keyword-return) · [Français](FR-CSharp-Keyword-return) · [Italiano](IT-CSharp-Keyword-return) · [Español](ES-CSharp-Keyword-return) · [繁體中文](ZH-TW-CSharp-Keyword-return) · [日本語](JA-CSharp-Keyword-return) · [한국어](KO-CSharp-Keyword-return)

# C#: `return`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

終止目前方法或函數；傳回非void方法的結果。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) { return value * 2; }
System.Console.WriteLine(Double(4));
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
return; / return expression; / return ref variable;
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
        Console.WriteLine(Functions.Double(4));
    }
}
public static class Functions { public static int Double(int value) { return value * 2; } }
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
        Functions.Report("");
        Functions.Report("Ready");
    }
}
public static class Functions { public static void Report(string value) { if (value.Length == 0) return; Console.WriteLine(value); } }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-return-statement)。
