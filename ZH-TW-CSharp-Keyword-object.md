[Українська](CSharp-Keyword-object) · [Русский](RU-CSharp-Keyword-object) · [English](EN-CSharp-Keyword-object) · [Deutsch](DE-CSharp-Keyword-object) · [Français](FR-CSharp-Keyword-object) · [Italiano](IT-CSharp-Keyword-object) · [Español](ES-CSharp-Keyword-object) · [繁體中文](ZH-TW-CSharp-Keyword-object) · [日本語](JA-CSharp-Keyword-object) · [한국어](KO-CSharp-Keyword-object)

# C#: `object`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

基礎物件類型.NET。當分配給object時，值type被打包。

## 句法

```csharp
object value = 42;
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
        object value = 42;
        if (value is int number) Console.WriteLine(number + 1);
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
        object[] values = ["ore", 12, true];
        foreach (object value in values) Console.WriteLine(value.GetType().Name);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types)。
