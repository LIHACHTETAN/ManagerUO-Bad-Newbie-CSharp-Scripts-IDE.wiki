[Українська](CSharp-Keyword-static) · [Русский](RU-CSharp-Keyword-static) · [English](EN-CSharp-Keyword-static) · [Deutsch](DE-CSharp-Keyword-static) · [Français](FR-CSharp-Keyword-static) · [Italiano](IT-CSharp-Keyword-static) · [Español](ES-CSharp-Keyword-static) · [繁體中文](ZH-TW-CSharp-Keyword-static) · [日本語](JA-CSharp-Keyword-static) · [한국어](KO-CSharp-Keyword-static)

# C#: `static`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

將成員綁定到類型而不是實例。靜態類別僅包含靜態成員； static lambda 不捕獲局部變數。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Tools.Double(4));
static class Tools { public static int Double(int x) => x * 2; }
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
static class Tools { public static int Value { get; } }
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
        Console.WriteLine(Tools.Double(6));
    }
}
public static class Tools { public static int Double(int value) => value * 2; }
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values.Select(static value => value * value).Sum());
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static)。
