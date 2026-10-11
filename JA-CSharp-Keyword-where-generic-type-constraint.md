[Українська](CSharp-Keyword-where-generic-type-constraint) · [Русский](RU-CSharp-Keyword-where-generic-type-constraint) · [English](EN-CSharp-Keyword-where-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-where-generic-type-constraint) · [Français](FR-CSharp-Keyword-where-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-where-generic-type-constraint) · [Español](ES-CSharp-Keyword-where-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-where-generic-type-constraint) · [日本語](JA-CSharp-Keyword-where-generic-type-constraint) · [한국어](KO-CSharp-Keyword-where-generic-type-constraint)

# C#: `where` — タイプパラメータ制限

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

型パラメーターの要件を指定します: 基本クラス、インターフェイス、クラス/構造体、new()、notnull、アンマネージ、およびその他の許可される組み合わせ。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Create<T>() where T : new() => new T();
System.Console.WriteLine(Create<Item>().Name);
class Item { public string Name => "Ore"; }
```

結果:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
where T : constraint1, constraint2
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
        Counter counter = Factory.Create<Counter>();
        Console.WriteLine(counter.Value);
    }
}
public class Counter { public int Value => 7; }
public static class Factory { public static T Create<T>() where T : class, new() => new T(); }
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
        Console.WriteLine(Values.Sum<Number>());
    }
}
public interface IValue { int Value { get; } }
public readonly struct Number : IValue { public int Value => 5; }
public static class Values { public static int Sum<T>() where T : struct, IValue { T value = new(); return value.Value; } }
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint)。
