[Українська](CSharp-Keyword-notnull) · [Русский](RU-CSharp-Keyword-notnull) · [English](EN-CSharp-Keyword-notnull) · [Deutsch](DE-CSharp-Keyword-notnull) · [Français](FR-CSharp-Keyword-notnull) · [Italiano](IT-CSharp-Keyword-notnull) · [Español](ES-CSharp-Keyword-notnull) · [繁體中文](ZH-TW-CSharp-Keyword-notnull) · [日本語](JA-CSharp-Keyword-notnull) · [한국어](KO-CSharp-Keyword-notnull)

# C#: `notnull`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

類型的通用限制必須不可為空。违规行为是通过可空分析来评估的，而不是自动运行时排除。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Echo<T>(T value) where T : notnull => value;
System.Console.WriteLine(Echo("ore"));
```

結果:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
where T : notnull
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
        Console.WriteLine(Values.Identity("ore"));
    }
}
public static class Values { public static T Identity<T>(T value) where T : notnull => value; }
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
        Storage<int> storage = new();
        storage.Put(1, "ore");
        Console.WriteLine(storage.Get(1));
    }
}
public class Storage<TKey> where TKey : notnull { private readonly Dictionary<TKey, string> values = new(); public void Put(TKey key, string value) { values[key] = value; } public string Get(TKey key) => values[key]; }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters#notnull-constraint)。
