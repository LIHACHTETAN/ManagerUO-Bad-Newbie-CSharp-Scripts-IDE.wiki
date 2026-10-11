[Українська](CSharp-Operator-Pointer) · [Русский](RU-CSharp-Operator-Pointer) · [English](EN-CSharp-Operator-Pointer) · [Deutsch](DE-CSharp-Operator-Pointer) · [Français](FR-CSharp-Operator-Pointer) · [Italiano](IT-CSharp-Operator-Pointer) · [Español](ES-CSharp-Operator-Pointer) · [繁體中文](ZH-TW-CSharp-Operator-Pointer) · [日本語](JA-CSharp-Operator-Pointer) · [한국어](KO-CSharp-Operator-Pointer)

# ポインタを使った操作

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

& アドレスを取得します。 * ポインターの名前を変更します。 -> ポインター ターゲットのメンバーにアクセスします。安全ではないメモリ寿命のコンプライアンスが必要です。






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
Type* pointer = &value; / *pointer / pointer->Member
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
        unsafe { int value = 3; int* pointer = &value; *pointer = 9; Console.WriteLine(value); }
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
        unsafe { Point value = new() { X = 2 }; Point* pointer = &value; pointer->X += 5; Console.WriteLine(value.X); }
    }
}
public struct Point { public int X; }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/pointer-related-operators)。
