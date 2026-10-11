[Українська](CSharp-Keyword-finally) · [Русский](RU-CSharp-Keyword-finally) · [English](EN-CSharp-Keyword-finally) · [Deutsch](DE-CSharp-Keyword-finally) · [Français](FR-CSharp-Keyword-finally) · [Italiano](IT-CSharp-Keyword-finally) · [Español](ES-CSharp-Keyword-finally) · [繁體中文](ZH-TW-CSharp-Keyword-finally) · [日本語](JA-CSharp-Keyword-finally) · [한국어](KO-CSharp-Keyword-finally)

# C#: `finally`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

在嘗試退出時執行最終操作，特別是在異常期間。發生碰撞時無法保證。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { System.Console.WriteLine("Work"); }
finally { System.Console.WriteLine("Cleanup"); }
```

結果:

```text
Work
Cleanup
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
finally { ... }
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
        try { int number = int.Parse("invalid"); Console.WriteLine(number); }
        catch (FormatException error) { Console.WriteLine(error.Message); }
        finally { Console.WriteLine("Finished"); }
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
        try { Validation.Positive(-1); }
        catch (ArgumentOutOfRangeException error) when (error.ParamName == "value") { Console.WriteLine("Negative value"); }
        finally { Console.WriteLine("Cleanup"); }
    }
}
public static class Validation { public static void Positive(int value) { if (value < 0) throw new ArgumentOutOfRangeException(nameof(value)); } }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-finally-statement)。
