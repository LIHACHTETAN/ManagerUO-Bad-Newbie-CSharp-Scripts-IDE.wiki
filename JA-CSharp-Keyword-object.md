[Українська](CSharp-Keyword-object) · [Русский](RU-CSharp-Keyword-object) · [English](EN-CSharp-Keyword-object) · [Deutsch](DE-CSharp-Keyword-object) · [Français](FR-CSharp-Keyword-object) · [Italiano](IT-CSharp-Keyword-object) · [Español](ES-CSharp-Keyword-object) · [繁體中文](ZH-TW-CSharp-Keyword-object) · [日本語](JA-CSharp-Keyword-object) · [한국어](KO-CSharp-Keyword-object)

# C#: `object`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

基本オブジェクト タイプ .NET。 object に割り当てられたときの値 type がパックされます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
object value = 42;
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
        object value = 42;
        if (value is int number) Console.WriteLine(number + 1);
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
        object[] values = ["ore", 12, true];
        foreach (object value in values) Console.WriteLine(value.GetType().Name);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types)。
