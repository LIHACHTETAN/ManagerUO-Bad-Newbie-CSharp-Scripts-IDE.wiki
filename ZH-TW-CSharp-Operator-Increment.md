[Українська](CSharp-Operator-Increment) · [Русский](RU-CSharp-Operator-Increment) · [English](EN-CSharp-Operator-Increment) · [Deutsch](DE-CSharp-Operator-Increment) · [Français](FR-CSharp-Operator-Increment) · [Italiano](IT-CSharp-Operator-Increment) · [Español](ES-CSharp-Operator-Increment) · [繁體中文](ZH-TW-CSharp-Operator-Increment) · [日本語](JA-CSharp-Operator-Increment) · [한국어](KO-CSharp-Operator-Increment)

# 遞增和遞減

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

前缀返回一个新值；后缀返回前一个。兩種形式都會修改變數。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
System.Console.WriteLine(count++);
System.Console.WriteLine(++count);
```

結果:

```text
2
4
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
++value / value++ / --value / value--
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
        int value = 2;
        Console.WriteLine(value++); Console.WriteLine(++value);
        Console.WriteLine(value--); Console.WriteLine(--value);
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
        int[] values = [10, 20, 30];
        int index = 0;
        while (index < values.Length) Console.WriteLine(values[index++]);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators)。
