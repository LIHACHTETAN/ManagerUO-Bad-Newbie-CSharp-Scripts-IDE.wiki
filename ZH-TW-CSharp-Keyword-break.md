[Українська](CSharp-Keyword-break) · [Русский](RU-CSharp-Keyword-break) · [English](EN-CSharp-Keyword-break) · [Deutsch](DE-CSharp-Keyword-break) · [Français](FR-CSharp-Keyword-break) · [Italiano](IT-CSharp-Keyword-break) · [Español](ES-CSharp-Keyword-break) · [繁體中文](ZH-TW-CSharp-Keyword-break) · [日本語](JA-CSharp-Keyword-break) · [한국어](KO-CSharp-Keyword-break)

# C#: `break`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

終止最近的循環或開關。沒有完成整個方法。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 5; i++)
{
    if (i == 2) break;
    System.Console.WriteLine(i);
}
```

結果:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
break;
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
        foreach (int value in new[] { 1, 3, 7, 9 }) { if (value > 5) break; Console.WriteLine(value); }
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
        int state = 2;
        switch (state) { case 1: Console.WriteLine("A"); break; case 2: Console.WriteLine("B"); break; }
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-break-statement)。
