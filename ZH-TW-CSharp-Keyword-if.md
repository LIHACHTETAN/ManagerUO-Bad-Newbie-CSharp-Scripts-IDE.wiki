[Українська](CSharp-Keyword-if) · [Русский](RU-CSharp-Keyword-if) · [English](EN-CSharp-Keyword-if) · [Deutsch](DE-CSharp-Keyword-if) · [Français](FR-CSharp-Keyword-if) · [Italiano](IT-CSharp-Keyword-if) · [Español](ES-CSharp-Keyword-if) · [繁體中文](ZH-TW-CSharp-Keyword-if) · [日本語](JA-CSharp-Keyword-if) · [한국어](KO-CSharp-Keyword-if)

# C#: `if`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

當邏輯表達式等於true時執行塊。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 30;
if (health < 50) System.Console.WriteLine("Low");
```

結果:

```text
Low
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
if (condition) { ... }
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
        int health = 35;
        if (health < 50) Console.WriteLine("Heal");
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
        string? name = "Archer";
        if (name is { Length: > 0 }) Console.WriteLine(name.ToUpperInvariant());
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement)。
