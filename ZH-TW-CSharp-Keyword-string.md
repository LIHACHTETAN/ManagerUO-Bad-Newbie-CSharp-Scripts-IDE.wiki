[Українська](CSharp-Keyword-string) · [Русский](RU-CSharp-Keyword-string) · [English](EN-CSharp-Keyword-string) · [Deutsch](DE-CSharp-Keyword-string) · [Français](FR-CSharp-Keyword-string) · [Italiano](IT-CSharp-Keyword-string) · [Español](ES-CSharp-Keyword-string) · [繁體中文](ZH-TW-CSharp-Keyword-string) · [日本語](JA-CSharp-Keyword-string) · [한국어](KO-CSharp-Keyword-string)

# C#: `string`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

程式碼元素UTF-16的不變序列。字串操作傳回新字串。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "Player";
System.Console.WriteLine($"Hello, {name}!");
```

結果:

```text
Hello, Player!
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
string message = "Ready";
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
        string name = "Player";
        string message = $"Hello, {name}!";
        Console.WriteLine(message);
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
        string text = " ore, wood, food ";
        string[] parts = text.Split(',', StringSplitOptions.TrimEntries);
        Console.WriteLine(string.Join(" | ", parts));
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types)。
