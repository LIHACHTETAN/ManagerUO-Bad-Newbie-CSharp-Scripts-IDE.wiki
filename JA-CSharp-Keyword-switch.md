[Українська](CSharp-Keyword-switch) · [Русский](RU-CSharp-Keyword-switch) · [English](EN-CSharp-Keyword-switch) · [Deutsch](DE-CSharp-Keyword-switch) · [Français](FR-CSharp-Keyword-switch) · [Italiano](IT-CSharp-Keyword-switch) · [Español](ES-CSharp-Keyword-switch) · [繁體中文](ZH-TW-CSharp-Keyword-switch) · [日本語](JA-CSharp-Keyword-switch) · [한국어](KO-CSharp-Keyword-switch)

# C#: `switch`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

値またはイメージによってブランチを選択します。 switch 式は結果を返します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int state = 1;
switch (state)
{
    case 1: System.Console.WriteLine("Ready"); break;
    default: System.Console.WriteLine("Unknown"); break;
}
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression)。
