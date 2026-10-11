[Українська](CSharp-Keyword-do) · [Русский](RU-CSharp-Keyword-do) · [English](EN-CSharp-Keyword-do) · [Deutsch](DE-CSharp-Keyword-do) · [Français](FR-CSharp-Keyword-do) · [Italiano](IT-CSharp-Keyword-do) · [Español](ES-CSharp-Keyword-do) · [繁體中文](ZH-TW-CSharp-Keyword-do) · [日本語](JA-CSharp-Keyword-do) · [한국어](KO-CSharp-Keyword-do)

# C#: `do`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

在檢查條件之前執行循環體，因此至少執行一次。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 5;
do { System.Console.WriteLine(count); } while (count < 0);
```

結果:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
do { ... } while (condition);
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
        int count = 0;
        do { Console.WriteLine(count++); } while (count < 3);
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
        int value = 20;
        do { value /= 2; Console.WriteLine(value); } while (value > 3);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-do-statement)。
