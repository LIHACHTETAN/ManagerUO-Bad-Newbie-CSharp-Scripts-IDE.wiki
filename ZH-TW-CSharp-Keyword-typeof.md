[Українська](CSharp-Keyword-typeof) · [Русский](RU-CSharp-Keyword-typeof) · [English](EN-CSharp-Keyword-typeof) · [Deutsch](DE-CSharp-Keyword-typeof) · [Français](FR-CSharp-Keyword-typeof) · [Italiano](IT-CSharp-Keyword-typeof) · [Español](ES-CSharp-Keyword-typeof) · [繁體中文](ZH-TW-CSharp-Keyword-typeof) · [日本語](JA-CSharp-Keyword-typeof) · [한국어](KO-CSharp-Keyword-typeof)

# C#: `typeof`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

傳回給定類型的 System.Type；操作數不是實例。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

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

## 句法

```csharp
typeof(Type) / typeof(Generic<>)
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
        Type type = typeof(Dictionary<string, int>);
        Console.WriteLine(type.FullName);
    }
}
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
        Type generic = typeof(List<>);
        Console.WriteLine(generic.IsGenericTypeDefinition);
        Console.WriteLine(typeof(int).IsValueType);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-typeof-operator)。
