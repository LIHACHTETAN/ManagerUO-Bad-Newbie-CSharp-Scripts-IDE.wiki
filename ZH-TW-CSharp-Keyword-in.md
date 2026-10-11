[Українська](CSharp-Keyword-in) · [Русский](RU-CSharp-Keyword-in) · [English](EN-CSharp-Keyword-in) · [Deutsch](DE-CSharp-Keyword-in) · [Français](FR-CSharp-Keyword-in) · [Italiano](IT-CSharp-Keyword-in) · [Español](ES-CSharp-Keyword-in) · [繁體中文](ZH-TW-CSharp-Keyword-in) · [日本語](JA-CSharp-Keyword-in) · [한국어](KO-CSharp-Keyword-in)

# C#: `in`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

參數中傳遞一個唯讀連結；在通用宣告中設定逆變；在 foreach 和 LINQ 中將元素與序列分開。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(in int value) => value * 2;
int count = 3;
System.Console.WriteLine(Double(in count));
```

結果:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
Method(in value) / interface IConsumer<in T> / foreach (var x in items)
```

## 例1：基本形式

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
        Point value = new(2, 3);
        Console.WriteLine(Geometry.Sum(in value));
    }
}
public readonly record struct Point(int X, int Y);
public static class Geometry { public static int Sum(in Point value) => value.X + value.Y; }
```

## 例2：另一種實用形式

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
        IConsumer<object> broad = new Writer();
        IConsumer<string> narrow = broad;
        narrow.Accept("ore");
    }
}
public interface IConsumer<in T> { void Accept(T value); }
public class Writer : IConsumer<object> { public void Accept(object value) { Console.WriteLine(value); } }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in)。
