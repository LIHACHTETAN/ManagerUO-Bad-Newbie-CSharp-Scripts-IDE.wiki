[Українська](CSharp-Keyword-file) · [Русский](RU-CSharp-Keyword-file) · [English](EN-CSharp-Keyword-file) · [Deutsch](DE-CSharp-Keyword-file) · [Français](FR-CSharp-Keyword-file) · [Italiano](IT-CSharp-Keyword-file) · [Español](ES-CSharp-Keyword-file) · [繁體中文](ZH-TW-CSharp-Keyword-file) · [日本語](JA-CSharp-Keyword-file) · [한국어](KO-CSharp-Keyword-file)

# C#: `file`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

限制類型對目前輸出檔的可見性。这是顶级类型修饰符，而不是类成员。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Helper.Double(3));
file static class Helper { public static int Double(int x) => x * 2; }
```

結果:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
file class Helper { ... }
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
        Console.WriteLine(Helper.Double(3));
    }
}
file static class Helper { public static int Double(int value) => value * 2; }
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
        Token value = new(7);
        Console.WriteLine(value.Value);
    }
}
file readonly record struct Token(int Value);
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/file)。
