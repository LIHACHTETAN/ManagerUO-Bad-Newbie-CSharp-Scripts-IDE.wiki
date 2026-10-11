[Українська](CSharp-Keyword-enum) · [Русский](RU-CSharp-Keyword-enum) · [English](EN-CSharp-Keyword-enum) · [Deutsch](DE-CSharp-Keyword-enum) · [Français](FR-CSharp-Keyword-enum) · [Italiano](IT-CSharp-Keyword-enum) · [Español](ES-CSharp-Keyword-enum) · [繁體中文](ZH-TW-CSharp-Keyword-enum) · [日本語](JA-CSharp-Keyword-enum) · [한국어](KO-CSharp-Keyword-enum)

# C#: `enum`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

聲明命名的整數值。 Flags描述獨立的位，但不會自動檢查值是否有效。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
State state = State.Ready;
System.Console.WriteLine(state);
enum State { Idle, Ready }
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
enum State { Idle, Active }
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
        State state = State.Active;
        Console.WriteLine($"{state}:{(int)state}");
    }
}
public enum State : byte { Idle = 0, Active = 1 }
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
        Options options = Options.Read | Options.Write;
        Console.WriteLine(options.HasFlag(Options.Read));
    }
}
[Flags] public enum Options { None = 0, Read = 1, Write = 2 }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)。
