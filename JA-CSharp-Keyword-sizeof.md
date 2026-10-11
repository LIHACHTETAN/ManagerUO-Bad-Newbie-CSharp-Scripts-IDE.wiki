[Українська](CSharp-Keyword-sizeof) · [Русский](RU-CSharp-Keyword-sizeof) · [English](EN-CSharp-Keyword-sizeof) · [Deutsch](DE-CSharp-Keyword-sizeof) · [Français](FR-CSharp-Keyword-sizeof) · [Italiano](IT-CSharp-Keyword-sizeof) · [Español](ES-CSharp-Keyword-sizeof) · [繁體中文](ZH-TW-CSharp-Keyword-sizeof) · [日本語](JA-CSharp-Keyword-sizeof) · [한국어](KO-CSharp-Keyword-sizeof)

# C#: `sizeof`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

アンマネージ型のサイズをバイト単位で返します。特定のプリミティブには安全でないコンテキストは必要ありません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(sizeof(int));
```

結果:

```text
4
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
sizeof(Type)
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

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/sizeof)。
