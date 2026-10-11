[Українська](CSharp-Keyword-uint) · [Русский](RU-CSharp-Keyword-uint) · [English](EN-CSharp-Keyword-uint) · [Deutsch](DE-CSharp-Keyword-uint) · [Français](FR-CSharp-Keyword-uint) · [Italiano](IT-CSharp-Keyword-uint) · [Español](ES-CSharp-Keyword-uint) · [繁體中文](ZH-TW-CSharp-Keyword-uint) · [日本語](JA-CSharp-Keyword-uint) · [한국어](KO-CSharp-Keyword-uint)

# C#: `uint`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

無符號 32 位元整數。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
uint amount = 12U;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
uint value = 120U;
```

變數的類型決定了運算的範圍和規則。要檢查整數溢出，請使用checked;用於文字轉換 - TryParse。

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
        uint first = 120U;
        uint second = 2;
        Console.WriteLine(first + second);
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
        uint[] values = [120U, 2, 3];
        foreach (uint value in values) Console.WriteLine(value);
        Console.WriteLine(uint.MaxValue);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
