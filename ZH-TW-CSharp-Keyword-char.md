[Українська](CSharp-Keyword-char) · [Русский](RU-CSharp-Keyword-char) · [English](EN-CSharp-Keyword-char) · [Deutsch](DE-CSharp-Keyword-char) · [Français](FR-CSharp-Keyword-char) · [Italiano](IT-CSharp-Keyword-char) · [Español](ES-CSharp-Keyword-char) · [繁體中文](ZH-TW-CSharp-Keyword-char) · [日本語](JA-CSharp-Keyword-char) · [한국어](KO-CSharp-Keyword-char)

# C#: `char`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

一個16位元碼元素UTF-16。符號以單引號書寫；一個 Unicode 字元可以由多個元素組成。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
char letter = 'A';
System.Console.WriteLine((int)letter);
```

結果:

```text
65
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
char letter = 'A';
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
        char letter = 'A';
        Console.WriteLine(char.ToLowerInvariant(letter));
        Console.WriteLine((int)letter);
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
        char[] letters = ['a', '7', 'Я'];
        foreach (char letter in letters) Console.WriteLine($"{letter}: {char.IsLetter(letter)}");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/char)。
