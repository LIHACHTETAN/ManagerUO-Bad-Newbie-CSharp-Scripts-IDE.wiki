[Українська](CSharp-Keyword-as) · [Русский](RU-CSharp-Keyword-as) · [English](EN-CSharp-Keyword-as) · [Deutsch](DE-CSharp-Keyword-as) · [Français](FR-CSharp-Keyword-as) · [Italiano](IT-CSharp-Keyword-as) · [Español](ES-CSharp-Keyword-as) · [繁體中文](ZH-TW-CSharp-Keyword-as) · [日本語](JA-CSharp-Keyword-as) · [한국어](KO-CSharp-Keyword-as)

# C#: `as`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

参照値または null 許容値を変換しようとします。変換が適合しない場合は、null を返します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = "ore";
string? text = value as string;
System.Console.WriteLine(text ?? "Missing");
```

結果:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
value as Type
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
        object value = "ore";
        string? text = value as string;
        Console.WriteLine(text ?? "Missing");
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
        object value = 12;
        int? number = value as int?;
        Console.WriteLine(number.GetValueOrDefault());
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-as-operator)。
