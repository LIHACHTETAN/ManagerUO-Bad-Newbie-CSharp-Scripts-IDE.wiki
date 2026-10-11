[Українська](CSharp-Operator-Cast) · [Русский](RU-CSharp-Operator-Cast) · [English](EN-CSharp-Operator-Cast) · [Deutsch](DE-CSharp-Operator-Cast) · [Français](FR-CSharp-Operator-Cast) · [Italiano](IT-CSharp-Operator-Cast) · [Español](ES-CSharp-Operator-Cast) · [繁體中文](ZH-TW-CSharp-Operator-Cast) · [日本語](JA-CSharp-Operator-Cast) · [한국어](KO-CSharp-Operator-Cast)

# 明示的な変換

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

明示的な変換、具体的には数値、参照キャスト、またはカスタムの明示的な演算子を要求します。不可能な参照キャストでは例外がスローされます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double value = 3.9;
System.Console.WriteLine((int)value);
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
(TargetType)value
```

## 例 1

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
        double value = 12.75;
        int whole = (int)value;
        Console.WriteLine(whole);
    }
}
```

## 例 2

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
        object value = "ore";
        string name = (string)value;
        Console.WriteLine(name.Length);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression)。
