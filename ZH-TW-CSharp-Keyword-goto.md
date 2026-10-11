[Українська](CSharp-Keyword-goto) · [Русский](RU-CSharp-Keyword-goto) · [English](EN-CSharp-Keyword-goto) · [Deutsch](DE-CSharp-Keyword-goto) · [Français](FR-CSharp-Keyword-goto) · [Italiano](IT-CSharp-Keyword-goto) · [Español](ES-CSharp-Keyword-goto) · [繁體中文](ZH-TW-CSharp-Keyword-goto) · [日本語](JA-CSharp-Keyword-goto) · [한국어](KO-CSharp-Keyword-goto)

# C#: `goto`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

跳到可用區域中的標籤、案例或預設值。小心使用：任意的轉換會使閱讀變得困難。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
goto finished;
finished:
System.Console.WriteLine("Done");
```

結果:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
goto label; / goto case value; / goto default;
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
        int attempt = 0;
        retry:
        attempt++;
        Console.WriteLine(attempt);
        if (attempt < 3) goto retry;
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
        int state = 1;
        switch (state) { case 1: Console.WriteLine("Prepare"); goto case 2; case 2: Console.WriteLine("Execute"); break; default: Console.WriteLine("Stop"); break; }
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement)。
