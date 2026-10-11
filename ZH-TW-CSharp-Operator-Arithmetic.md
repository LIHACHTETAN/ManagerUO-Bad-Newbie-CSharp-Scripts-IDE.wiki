[Українська](CSharp-Operator-Arithmetic) · [Русский](RU-CSharp-Operator-Arithmetic) · [English](EN-CSharp-Operator-Arithmetic) · [Deutsch](DE-CSharp-Operator-Arithmetic) · [Français](FR-CSharp-Operator-Arithmetic) · [Italiano](IT-CSharp-Operator-Arithmetic) · [Español](ES-CSharp-Operator-Arithmetic) · [繁體中文](ZH-TW-CSharp-Operator-Arithmetic) · [日本語](JA-CSharp-Operator-Arithmetic) · [한국어](KO-CSharp-Operator-Arithmetic)

# 算術

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

計算和、差、乘積、商數和餘數。整數除法丟棄小數部分；一元 +/- 設定符號。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(7 / 2);
double quotient = 7.0 / 2;
System.Console.WriteLine(quotient.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

結果:

```text
3
3.5
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
left + right / left % right / -value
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
        int left = 17, right = 5;
        Console.WriteLine($"{left + right}:{left - right}:{left * right}:{left / right}:{left % right}");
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
        double value = 17.0 / 5.0;
        Console.WriteLine($"{+value}:{-value}:{Math.Round(value, 2)}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators)。
