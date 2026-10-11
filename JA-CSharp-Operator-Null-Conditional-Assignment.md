[Українська](CSharp-Operator-Null-Conditional-Assignment) · [Русский](RU-CSharp-Operator-Null-Conditional-Assignment) · [English](EN-CSharp-Operator-Null-Conditional-Assignment) · [Deutsch](DE-CSharp-Operator-Null-Conditional-Assignment) · [Français](FR-CSharp-Operator-Null-Conditional-Assignment) · [Italiano](IT-CSharp-Operator-Null-Conditional-Assignment) · [Español](ES-CSharp-Operator-Null-Conditional-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Null-Conditional-Assignment) · [日本語](JA-CSharp-Operator-Null-Conditional-Assignment) · [한국어](KO-CSharp-Operator-Null-Conditional-Assignment)

# null 条件付きによる代入

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

C# 14 null では、条件付きアクセスが割り当ての左側の部分になる可能性があります。受信機がnullの場合、右側の部分は計算されません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[]? values = null;
int calls = 0;
int Compute() { calls++; return 7; }
values?[0] = Compute();
System.Console.WriteLine(calls);
```

結果:

```text
0
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
receiver?.Property = value; / values?[index] = value;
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
        Profile? profile = new();
        profile?.Name = "Archer";
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public string Name { get; set; } = ""; }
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
        int[]? values = null;
        int calls = 0;
        int Compute() { calls++; return 7; }
        values?[0] = Compute();
        Console.WriteLine(calls);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#null-conditional-assignment)。
