[Українська](CSharp-Keyword-get) · [Русский](RU-CSharp-Keyword-get) · [English](EN-CSharp-Keyword-get) · [Deutsch](DE-CSharp-Keyword-get) · [Français](FR-CSharp-Keyword-get) · [Italiano](IT-CSharp-Keyword-get) · [Español](ES-CSharp-Keyword-get) · [繁體中文](ZH-TW-CSharp-Keyword-get) · [日本語](JA-CSharp-Keyword-get) · [한국어](KO-CSharp-Keyword-get)

# C#: `get`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

プロパティまたはインデクサーの値を読み取ります。計算を実行できます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Count);
class Item { public int Count { get { return 3; } } }
```

結果:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
get => expression; / get { return expression; }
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
        Meter value = new();
        value.Amount = -2;
        Console.WriteLine(value.Amount);
    }
}
public class Meter { private int amount; public int Amount { get => amount; set => amount = Math.Max(0, value); } }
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
        Storage storage = new();
        storage[0] = "ore";
        Console.WriteLine(storage[0]);
    }
}
public class Storage { private readonly string[] values = new string[2]; public string this[int index] { get => values[index]; set => values[index] = value; } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/get)。
