[Українська](CSharp-Keyword-typeof) · [Русский](RU-CSharp-Keyword-typeof) · [English](EN-CSharp-Keyword-typeof) · [Deutsch](DE-CSharp-Keyword-typeof) · [Français](FR-CSharp-Keyword-typeof) · [Italiano](IT-CSharp-Keyword-typeof) · [Español](ES-CSharp-Keyword-typeof) · [繁體中文](ZH-TW-CSharp-Keyword-typeof) · [日本語](JA-CSharp-Keyword-typeof) · [한국어](KO-CSharp-Keyword-typeof)

# C#: `typeof`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

指定された型の System.Type を返します。オペランドはインスタンスではありません。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(typeof(int).Name);
```

結果:

```text
Int32
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
typeof(Type) / typeof(Generic<>)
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
        Type type = typeof(Dictionary<string, int>);
        Console.WriteLine(type.FullName);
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
        Type generic = typeof(List<>);
        Console.WriteLine(generic.IsGenericTypeDefinition);
        Console.WriteLine(typeof(int).IsValueType);
    }
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-typeof-operator)。
