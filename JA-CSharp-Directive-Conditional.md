[Українська](CSharp-Directive-Conditional) · [Русский](RU-CSharp-Directive-Conditional) · [English](EN-CSharp-Directive-Conditional) · [Deutsch](DE-CSharp-Directive-Conditional) · [Français](FR-CSharp-Directive-Conditional) · [Italiano](IT-CSharp-Directive-Conditional) · [Español](ES-CSharp-Directive-Conditional) · [繁體中文](ZH-TW-CSharp-Directive-Conditional) · [日本語](JA-CSharp-Directive-Conditional) · [한국어](KO-CSharp-Directive-Conditional)

# 条件付きコンパイル

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

コンパイル中に、ランタイム変数ではなくシンボルによってソース コードの一部を選択します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

## 構文

```csharp
#if FEATURE
// code
#elif OTHER
// other code
#else
// fallback
#endif
```

## 例 1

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

## 例 2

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

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
