[Українська](CSharp-Operator-Bitwise) · [Русский](RU-CSharp-Operator-Bitwise) · [English](EN-CSharp-Operator-Bitwise) · [Deutsch](DE-CSharp-Operator-Bitwise) · [Français](FR-CSharp-Operator-Bitwise) · [Italiano](IT-CSharp-Operator-Bitwise) · [Español](ES-CSharp-Operator-Bitwise) · [繁體中文](ZH-TW-CSharp-Operator-Bitwise) · [日本語](JA-CSharp-Operator-Bitwise) · [한국어](KO-CSharp-Operator-Bitwise)

# 鑽頭和山體滑坡

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

處理整數位。 >> 對於有符號，此值儲存符號； >>> 執行無符號補零移位。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int flags = 1 | 2;
System.Console.WriteLine(flags & 2);
```

結果:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
mask & flag / value << count / value >>> count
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
        int flags = 0b0101;
        Console.WriteLine($"{flags & 0b0011}:{flags | 0b0010}:{flags ^ 0b0001}:{~flags}");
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
        int value = -8;
        Console.WriteLine($"{value << 1}:{value >> 1}:{value >>> 1}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/bitwise-and-shift-operators)。
