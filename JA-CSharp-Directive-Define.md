[Українська](CSharp-Directive-Define) · [Русский](RU-CSharp-Directive-Define) · [English](EN-CSharp-Directive-Define) · [Deutsch](DE-CSharp-Directive-Define) · [Français](FR-CSharp-Directive-Define) · [Italiano](IT-CSharp-Directive-Define) · [Español](ES-CSharp-Directive-Define) · [繁體中文](ZH-TW-CSharp-Directive-Define) · [日本語](JA-CSharp-Directive-Define) · [한국어](KO-CSharp-Directive-Define)

# シンボルをコンパイルする

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

#define はローカル文字を宣言し、#undef はそれをオーバーライドします。ディレクティブは、最初の通常のファイル トークンの前に配置されます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#undef REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

結果:

```text
Disabled
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
#define NAME / #undef NAME
```

## 例 1

```csharp
#define REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #endif
    }
}
```

## 例 2

```csharp
#define REPORT
#undef REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #else
        Console.WriteLine("Disabled");
        #endif
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
