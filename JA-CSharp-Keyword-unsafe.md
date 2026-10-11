[Українська](CSharp-Keyword-unsafe) · [Русский](RU-CSharp-Keyword-unsafe) · [English](EN-CSharp-Keyword-unsafe) · [Deutsch](DE-CSharp-Keyword-unsafe) · [Français](FR-CSharp-Keyword-unsafe) · [Italiano](IT-CSharp-Keyword-unsafe) · [Español](ES-CSharp-Keyword-unsafe) · [繁體中文](ZH-TW-CSharp-Keyword-unsafe) · [日本語](JA-CSharp-Keyword-unsafe) · [한국어](KO-CSharp-Keyword-unsafe)

# C#: `unsafe`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

指定されたスコープでポインター構文を許可します。通常のプロジェクトをコンパイルするには、AllowUnsafeBlocks が必要です。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    int value = 3;
    int* pointer = &value;
    *pointer = 7;
    System.Console.WriteLine(value);
}
```

プロジェクトで `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>` を有効にしてください。ポインターは示されたスコープ内でのみ有効です。

結果:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
unsafe { Type* pointer = ...; }
```

.csprojでは、<AllowUnsafeBlocks>true</AllowUnsafeBlocks>を設定します。マネージド データの場合は、通常、生のポインターを使用せずに Span<T> を使用する方が簡単です。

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
        unsafe { int* values = stackalloc int[2]; values[0] = 3; values[1] = 7; Console.WriteLine(values[0] + values[1]); Console.WriteLine(sizeof(int)); }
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
        int[] values = [2, 4, 6];
        unsafe { fixed (int* pointer = values) { pointer[1] = 9; Console.WriteLine(*(pointer + 1)); Console.WriteLine(sizeof(long)); } }
        Console.WriteLine(values[1]);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/unsafe)。
