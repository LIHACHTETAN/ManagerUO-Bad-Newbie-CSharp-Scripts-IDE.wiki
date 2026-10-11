[Українська](CSharp-Keyword-async) · [Русский](RU-CSharp-Keyword-async) · [English](EN-CSharp-Keyword-async) · [Deutsch](DE-CSharp-Keyword-async) · [Français](FR-CSharp-Keyword-async) · [Italiano](IT-CSharp-Keyword-async) · [Español](ES-CSharp-Keyword-async) · [繁體中文](ZH-TW-CSharp-Keyword-async) · [日本語](JA-CSharp-Keyword-async) · [한국어](KO-CSharp-Keyword-async)

# C#: `async`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

呼び出し可能メンバーでの await を有効にします。このメソッドは、Task、Task<T>、ValueTask、または非同期シーケンスを返すことができます。 async 自体は別のスレッドを開始しません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
async System.Threading.Tasks.Task<int> ReadAsync()
{
    await System.Threading.Tasks.Task.Delay(1);
    return 7;
}
System.Console.WriteLine(await ReadAsync());
```

結果:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
async Task MethodAsync() { await ...; }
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
        int result = await Jobs.DoubleAsync(4);
        Console.WriteLine(result);
    }
}
public static class Jobs { public static async Task<int> DoubleAsync(int value) { await Task.Delay(1); return value * 2; } }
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
        Task<int>[] jobs = [Jobs.CountAsync(2), Jobs.CountAsync(3)];
        int[] results = await Task.WhenAll(jobs);
        Console.WriteLine(results.Sum());
    }
}
public static class Jobs { public static async Task<int> CountAsync(int value) { await Task.Yield(); return value; } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/async)。
