[Українська](CSharp-Keyword-delegate) · [Русский](RU-CSharp-Keyword-delegate) · [English](EN-CSharp-Keyword-delegate) · [Deutsch](DE-CSharp-Keyword-delegate) · [Français](FR-CSharp-Keyword-delegate) · [Italiano](IT-CSharp-Keyword-delegate) · [Español](ES-CSharp-Keyword-delegate) · [繁體中文](ZH-TW-CSharp-Keyword-delegate) · [日本語](JA-CSharp-Keyword-delegate) · [한국어](KO-CSharp-Keyword-delegate)

# C#: `delegate`

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

呼び出し可能な参照型または匿名メソッドを宣言します。 delegate* は、安全でないコードで関数ポインターを記述します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Twice twice = value => value * 2;
System.Console.WriteLine(twice(4));
delegate int Twice(int value);
```

結果:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 構文

```csharp
delegate ReturnType Name(...); / delegate(...) { ... } / delegate*<...>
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
        Transform change = value => value * 2;
        Console.WriteLine(change(4));
    }
}
public delegate int Transform(int value);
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
        Func<int, int> square = delegate(int value) { return value * value; };
        Action<string> report = text => Console.WriteLine(text);
        report(square(3).ToString());
    }
}
```

## 例 3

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
        Change increment = (ref value) => value++;
        int number = 4; increment(ref number);
        Console.WriteLine(number);
    }
}
public delegate void Change(ref int value);
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types)。
