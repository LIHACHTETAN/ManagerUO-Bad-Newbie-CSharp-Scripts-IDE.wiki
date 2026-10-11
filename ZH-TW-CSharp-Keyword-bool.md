[Українська](CSharp-Keyword-bool) · [Русский](RU-CSharp-Keyword-bool) · [English](EN-CSharp-Keyword-bool) · [Deutsch](DE-CSharp-Keyword-bool) · [Français](FR-CSharp-Keyword-bool) · [Italiano](IT-CSharp-Keyword-bool) · [Español](ES-CSharp-Keyword-bool) · [繁體中文](ZH-TW-CSharp-Keyword-bool) · [日本語](JA-CSharp-Keyword-bool) · [한국어](KO-CSharp-Keyword-bool)

# C#: `bool`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

具有兩個值的布林類型：true和false。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

結果:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
bool ready = true; bool stopped = false;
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
        bool ready = true; bool stopped = false;
        Console.WriteLine(ready && !stopped);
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
        bool[] flags = [true, false, true];
        int enabled = flags.Count(value => value == true);
        Console.WriteLine(enabled);
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool)。
