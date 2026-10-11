[Українська](CSharp-Operator-Alias-Qualifier) · [Русский](RU-CSharp-Operator-Alias-Qualifier) · [English](EN-CSharp-Operator-Alias-Qualifier) · [Deutsch](DE-CSharp-Operator-Alias-Qualifier) · [Français](FR-CSharp-Operator-Alias-Qualifier) · [Italiano](IT-CSharp-Operator-Alias-Qualifier) · [Español](ES-CSharp-Operator-Alias-Qualifier) · [繁體中文](ZH-TW-CSharp-Operator-Alias-Qualifier) · [日本語](JA-CSharp-Operator-Alias-Qualifier) · [한국어](KO-CSharp-Operator-Alias-Qualifier)

# ニックネーム修飾子

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

グローバルまたは指定されたエイリアスを介して名前空間を参照します。 extern エイリアスは、異なるアセンブリ内の同じ名前の型を区別できます。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
global::System.Console.WriteLine("Ready");
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
global::Namespace.Type / alias::Type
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
        global::System.Console.WriteLine(typeof(global::System.String).Name);
    }
}
```

## 例 2

```csharp
using Core = System;
public static class Program { public static void Main() { Core::Console.WriteLine(Core::Math.Abs(-4)); } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/namespace-alias-qualifier)。
