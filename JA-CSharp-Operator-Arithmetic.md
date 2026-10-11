[Українська](CSharp-Operator-Arithmetic) · [Русский](RU-CSharp-Operator-Arithmetic) · [English](EN-CSharp-Operator-Arithmetic) · [Deutsch](DE-CSharp-Operator-Arithmetic) · [Français](FR-CSharp-Operator-Arithmetic) · [Italiano](IT-CSharp-Operator-Arithmetic) · [Español](ES-CSharp-Operator-Arithmetic) · [繁體中文](ZH-TW-CSharp-Operator-Arithmetic) · [日本語](JA-CSharp-Operator-Arithmetic) · [한국어](KO-CSharp-Operator-Arithmetic)

# 算術

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

和、差、積、商、余りを計算します。整数の除算では小数部分が切り捨てられます。単項 +/− は符号を設定します。

## 構文

```csharp
left + right / left % right / -value
```

## 例 1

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
        int left = 17, right = 5;
        Console.WriteLine($"{left + right}:{left - right}:{left * right}:{left / right}:{left % right}");
    }
}
```

## 例 2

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
        double value = 17.0 / 5.0;
        Console.WriteLine($"{+value}:{-value}:{Math.Round(value, 2)}");
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators)。
