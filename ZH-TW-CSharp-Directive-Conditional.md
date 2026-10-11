[Українська](CSharp-Directive-Conditional) · [Русский](RU-CSharp-Directive-Conditional) · [English](EN-CSharp-Directive-Conditional) · [Deutsch](DE-CSharp-Directive-Conditional) · [Français](FR-CSharp-Directive-Conditional) · [Italiano](IT-CSharp-Directive-Conditional) · [Español](ES-CSharp-Directive-Conditional) · [繁體中文](ZH-TW-CSharp-Directive-Conditional) · [日本語](JA-CSharp-Directive-Conditional) · [한국어](KO-CSharp-Directive-Conditional)

# 條件編譯

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

在編譯期間透過符號而不是運行時變數選擇部分原始程式碼。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

結果:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
#if FEATURE
// code
#elif OTHER
// other code
#else
// fallback
#endif
```

## 範例1

```csharp
#define FEATURE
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
        #if FEATURE
        Console.WriteLine("Feature enabled");
        #else
        Console.WriteLine("Fallback");
        #endif
    }
}
```

## 範例2

```csharp
#define SECOND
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
        #if FIRST
        Console.WriteLine("First");
        #elif SECOND
        Console.WriteLine("Second");
        #else
        Console.WriteLine("Neither");
        #endif
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
