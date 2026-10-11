[Українська](CSharp-Keyword-nint) · [Русский](RU-CSharp-Keyword-nint) · [English](EN-CSharp-Keyword-nint) · [Deutsch](DE-CSharp-Keyword-nint) · [Français](FR-CSharp-Keyword-nint) · [Italiano](IT-CSharp-Keyword-nint) · [Español](ES-CSharp-Keyword-nint) · [繁體中文](ZH-TW-CSharp-Keyword-nint) · [日本語](JA-CSharp-Keyword-nint) · [한국어](KO-CSharp-Keyword-nint)

# C#: `nint`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

有符號整數 機器指針的大小。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nint amount = 12;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
nint value = 120;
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
        nint first = 120;
        nint second = 2;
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
        nint[] values = [120, 2, 3];
        foreach (nint value in values) Console.WriteLine(value);
        Console.WriteLine(nint.MaxValue);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
