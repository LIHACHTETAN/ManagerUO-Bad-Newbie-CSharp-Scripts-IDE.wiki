[Українська](CSharp-Operator-Interpolation) · [Русский](RU-CSharp-Operator-Interpolation) · [English](EN-CSharp-Operator-Interpolation) · [Deutsch](DE-CSharp-Operator-Interpolation) · [Français](FR-CSharp-Operator-Interpolation) · [Italiano](IT-CSharp-Operator-Interpolation) · [Español](ES-CSharp-Operator-Interpolation) · [繁體中文](ZH-TW-CSharp-Operator-Interpolation) · [日本語](JA-CSharp-Operator-Interpolation) · [한국어](KO-CSharp-Operator-Interpolation)

# 行形式

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

插值計算字串中的插入；逐字保留反斜線； raw-literal 有助於嵌套引號和多行文字。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine($"Count={count}");
```

結果:

```text
Count=3
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
$"{value:format}" / @"text" / """text"""
```

## 範例1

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
        decimal amount = 12.5M;
        string text = $"Amount: {amount:F2}";
        Console.WriteLine(text);
        Console.WriteLine(@"C:\Scripts\Data");
    }
}
```

## 範例2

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
        string json = """{"name":"ore","count":3}""";
        Console.WriteLine(json);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/string-interpolation)。
