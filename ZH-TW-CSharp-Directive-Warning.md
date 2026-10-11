[Українська](CSharp-Directive-Warning) · [Русский](RU-CSharp-Directive-Warning) · [English](EN-CSharp-Directive-Warning) · [Deutsch](DE-CSharp-Directive-Warning) · [Français](FR-CSharp-Directive-Warning) · [Italiano](IT-CSharp-Directive-Warning) · [Español](ES-CSharp-Directive-Warning) · [繁體中文](ZH-TW-CSharp-Directive-Warning) · [日本語](JA-CSharp-Directive-Warning) · [한국어](KO-CSharp-Directive-Warning)

# 編譯器訊息

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

新增版權警告。如果警告不被解釋為錯誤，則警告本身不會停止編譯。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#warning Review this example
System.Console.WriteLine("Ready");
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
#warning message
```

## 範例1

```csharp
#warning Review the sample configuration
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
        Console.WriteLine("Ready");
    }
}
```

## 範例2

```csharp
#define SAMPLE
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
        #if SAMPLE
        #warning Sample mode is active
        #endif
        Console.WriteLine("Mode selected");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
