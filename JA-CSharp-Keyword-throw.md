[Українська](CSharp-Keyword-throw) · [Русский](RU-CSharp-Keyword-throw) · [English](EN-CSharp-Keyword-throw) · [Deutsch](DE-CSharp-Keyword-throw) · [Français](FR-CSharp-Keyword-throw) · [Italiano](IT-CSharp-Keyword-throw) · [Español](ES-CSharp-Keyword-throw) · [繁體中文](ZH-TW-CSharp-Keyword-throw) · [日本語](JA-CSharp-Keyword-throw) · [한국어](KO-CSharp-Keyword-throw)

# C#: `throw`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

例外をスローまたは再スローします。投げる; catch には初期スタックが格納されます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.InvalidOperationException("Stop"); }
catch (System.InvalidOperationException error) { System.Console.WriteLine(error.Message); }
```

結果:

```text
Stop
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
throw new Exception(...); / throw;
```

## 例 1: 基本形式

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
        try { int number = int.Parse("invalid"); Console.WriteLine(number); }
        catch (FormatException error) { Console.WriteLine(error.Message); }
        finally { Console.WriteLine("Finished"); }
    }
}
```

## 例 2: 別の実用的な形式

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
        try { Validation.Positive(-1); }
        catch (ArgumentOutOfRangeException error) when (error.ParamName == "value") { Console.WriteLine("Negative value"); }
        finally { Console.WriteLine("Cleanup"); }
    }
}
public static class Validation { public static void Positive(int value) { if (value < 0) throw new ArgumentOutOfRangeException(nameof(value)); } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-throw-statement)。
