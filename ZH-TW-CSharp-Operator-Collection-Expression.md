[Українська](CSharp-Operator-Collection-Expression) · [Русский](RU-CSharp-Operator-Collection-Expression) · [English](EN-CSharp-Operator-Collection-Expression) · [Deutsch](DE-CSharp-Operator-Collection-Expression) · [Français](FR-CSharp-Operator-Collection-Expression) · [Italiano](IT-CSharp-Operator-Collection-Expression) · [Español](ES-CSharp-Operator-Collection-Expression) · [繁體中文](ZH-TW-CSharp-Operator-Collection-Expression) · [日本語](JA-CSharp-Operator-Collection-Expression) · [한국어](KO-CSharp-Operator-Collection-Expression)

# 收藏與傳播

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

集合表達式需要目標類型； spread 新增另一個序列的元素。不要將傳播範圍與範圍混淆。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] first = [1, 2];
int[] all = [.. first, 3];
System.Console.WriteLine(string.Join(",", all));
```

結果:

```text
1,2,3
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
int[] values = [1, ..other, 5];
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
        int[] middle = [2, 3];
        int[] values = [1, ..middle, 4];
        Console.WriteLine(string.Join(",", values));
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
        List<string> names = ["ore", "wood"];
        List<string> all = [..names, "food"];
        Console.WriteLine(all.Count);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions)。
