[Українська](CSharp-Keyword-as) · [Русский](RU-CSharp-Keyword-as) · [English](EN-CSharp-Keyword-as) · [Deutsch](DE-CSharp-Keyword-as) · [Français](FR-CSharp-Keyword-as) · [Italiano](IT-CSharp-Keyword-as) · [Español](ES-CSharp-Keyword-as) · [繁體中文](ZH-TW-CSharp-Keyword-as) · [日本語](JA-CSharp-Keyword-as) · [한국어](KO-CSharp-Keyword-as)

# C#: `as`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

嘗試轉換引用或可為 null 的值；如果轉換不合適，則傳回 null。

## 句法

```csharp
value as Type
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
        object value = "ore";
        string? text = value as string;
        Console.WriteLine(text ?? "Missing");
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
        object value = 12;
        int? number = value as int?;
        Console.WriteLine(number.GetValueOrDefault());
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-as-operator)。
