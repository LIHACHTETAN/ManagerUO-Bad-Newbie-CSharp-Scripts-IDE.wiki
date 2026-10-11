[Українська](CSharp-Keyword-byte) · [Русский](RU-CSharp-Keyword-byte) · [English](EN-CSharp-Keyword-byte) · [Deutsch](DE-CSharp-Keyword-byte) · [Français](FR-CSharp-Keyword-byte) · [Italiano](IT-CSharp-Keyword-byte) · [Español](ES-CSharp-Keyword-byte) · [繁體中文](ZH-TW-CSharp-Keyword-byte) · [日本語](JA-CSharp-Keyword-byte) · [한국어](KO-CSharp-Keyword-byte)

# C#: `byte`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

一個無符號 8 位元整數，從 0 到 255。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
byte amount = 12;
System.Console.WriteLine(amount + 2);
```

結果:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
byte value = 12;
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
        byte first = 12;
        byte second = 2;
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
        byte[] values = [12, 2, 3];
        foreach (byte value in values) Console.WriteLine(value);
        Console.WriteLine(byte.MaxValue);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types)。
