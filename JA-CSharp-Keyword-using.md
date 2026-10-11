[Українська](CSharp-Keyword-using) · [Русский](RU-CSharp-Keyword-using) · [English](EN-CSharp-Keyword-using) · [Deutsch](DE-CSharp-Keyword-using) · [Français](FR-CSharp-Keyword-using) · [Italiano](IT-CSharp-Keyword-using) · [Español](ES-CSharp-Keyword-using) · [繁體中文](ZH-TW-CSharp-Keyword-using) · [日本語](JA-CSharp-Keyword-using) · [한국어](KO-CSharp-Keyword-using)

# C#: `using`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

名前のインポート、エイリアスの設定、または IDisposable/IAsyncDisposable リソースの管理を行います。インポート自体は、不足している依存関係を追加しません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
using System;
using (var stream = new System.IO.MemoryStream())
{
    stream.WriteByte(65);
    Console.WriteLine(stream.Length);
}
```

結果:

```text
1
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
using Namespace; / using Alias = Type; / using var resource = ...; / await using ...;
```

using 宣言はスコープの終わりまで有効です。 .csx の場合、スクリプト構文に対してトップレベルの宣言があいまいな場合は、using (...) { ... } を使用します。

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
        using var stream = new MemoryStream();
        stream.WriteByte(65);
        Console.WriteLine(stream.Length);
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
        await using var stream = new MemoryStream();
        await stream.WriteAsync(new byte[] { 1, 2, 3 });
        Console.WriteLine(stream.Length);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using)。
