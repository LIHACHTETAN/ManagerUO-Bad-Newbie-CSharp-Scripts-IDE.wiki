[Українська](CSharp-Keyword-case) · [Русский](RU-CSharp-Keyword-case) · [English](EN-CSharp-Keyword-case) · [Deutsch](DE-CSharp-Keyword-case) · [Français](FR-CSharp-Keyword-case) · [Italiano](IT-CSharp-Keyword-case) · [Español](ES-CSharp-Keyword-case) · [繁體中文](ZH-TW-CSharp-Keyword-case) · [日本語](JA-CSharp-Keyword-case) · [한국어](KO-CSharp-Keyword-case)

# C#: `case`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

switch ステートメントの分岐を宣言します。値、タイプ、パターン、および when 条件をサポートします。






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

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-switch-statement)。
