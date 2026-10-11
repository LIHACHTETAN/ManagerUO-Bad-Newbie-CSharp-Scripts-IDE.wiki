[Українська](CSharp-Operator-Assignment) · [Русский](RU-CSharp-Operator-Assignment) · [English](EN-CSharp-Operator-Assignment) · [Deutsch](DE-CSharp-Operator-Assignment) · [Français](FR-CSharp-Operator-Assignment) · [Italiano](IT-CSharp-Operator-Assignment) · [Español](ES-CSharp-Operator-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Assignment) · [日本語](JA-CSharp-Operator-Assignment) · [한국어](KO-CSharp-Operator-Assignment)

# 撥款

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

將值儲存在變數或可寫入成員中。複合表格應用運算並記錄結果，而不重複左側的計算。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

結果:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
value = expression / value += amount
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
        int value = 10;
        value += 5; value -= 2; value *= 3; value /= 2; value %= 7;
        Console.WriteLine(value);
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
        int mask = 0b0011;
        mask |= 0b0100; mask &= 0b0111; mask ^= 0b0001;
        mask <<= 2; mask >>= 1; mask >>>= 1;
        Console.WriteLine(mask);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/assignment-operator)。
