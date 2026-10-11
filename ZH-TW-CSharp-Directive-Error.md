[Українська](CSharp-Directive-Error) · [Русский](RU-CSharp-Directive-Error) · [English](EN-CSharp-Directive-Error) · [Deutsch](DE-CSharp-Directive-Error) · [Français](FR-CSharp-Directive-Error) · [Italiano](IT-CSharp-Directive-Error) · [Español](ES-CSharp-Directive-Error) · [繁體中文](ZH-TW-CSharp-Directive-Error) · [日本語](JA-CSharp-Directive-Error) · [한국어](KO-CSharp-Directive-Error)

# 明顯的編譯錯誤

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

如果指令屬於活動分支，則停止編譯並出現作者錯誤。這些例子顯示了故意拒絕的條件。

## 句法

```csharp
#error message
```

這些範例故意不編譯。設定所需的配置後，刪除錯誤或將其移至非活動分支。

**狀態：故意編譯錯誤。 **

## 範例1

```csharp
#error Missing required configuration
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
        Console.WriteLine("Never reached");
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
        #if !CONFIGURED
        #error Define CONFIGURED before compiling
        #endif
        Console.WriteLine("Configured");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
