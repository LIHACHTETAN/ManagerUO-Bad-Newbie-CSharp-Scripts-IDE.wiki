[Українська](CSharp-Operator-Logical) · [Русский](RU-CSharp-Operator-Logical) · [English](EN-CSharp-Operator-Logical) · [Deutsch](DE-CSharp-Operator-Logical) · [Français](FR-CSharp-Operator-Logical) · [Italiano](IT-CSharp-Operator-Logical) · [Español](ES-CSharp-Operator-Logical) · [繁體中文](ZH-TW-CSharp-Operator-Logical) · [日本語](JA-CSharp-Operator-Logical) · [한국어](KO-CSharp-Operator-Logical)

# 論理演算

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

&& と ||正しい部分を見逃す可能性があります。 & と |両方を計算します。 ！否定、^ は論理値の違いをチェックします。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

結果:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
!condition / left && right / left || right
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
        bool ready = true, blocked = false;
        Console.WriteLine($"{!blocked}:{ready && !blocked}:{ready || blocked}:{ready ^ blocked}");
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
        int calls = 0;
        bool Check() { calls++; return true; }
        bool shortResult = false && Check();
        bool fullResult = false & Check();
        Console.WriteLine($"{shortResult}:{fullResult}:{calls}");
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators)。
