[Українська](CSharp-Keyword-extern) · [Русский](RU-CSharp-Keyword-extern) · [English](EN-CSharp-Keyword-extern) · [Deutsch](DE-CSharp-Keyword-extern) · [Français](FR-CSharp-Keyword-extern) · [Italiano](IT-CSharp-Keyword-extern) · [Español](ES-CSharp-Keyword-extern) · [繁體中文](ZH-TW-CSharp-Keyword-extern) · [日本語](JA-CSharp-Keyword-extern) · [한국어](KO-CSharp-Keyword-extern)

# C#: `extern`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

聲明在C#程式碼之外實現的成員；典型的透過DllImport進行本機互通。 extern alias 指定外部組件別名。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
class NativeMethods
{
    [System.Runtime.InteropServices.DllImport("kernel32.dll")]
    public static extern uint GetCurrentProcessId();
}
```

僅宣告：此程式碼編譯為程式庫；要執行，請從 Main 呼叫。

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
[DllImport(...)] public static extern ReturnType Method(...);
```

這兩個本機範例適用於 Windows。函式庫名稱、ABI 和功能可用性取決於平台；編譯本身不會檢查它們是否存在。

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
        Console.WriteLine(Native.GetCurrentProcessId());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern uint GetCurrentProcessId(); }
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
        Console.WriteLine(Native.GetTickCount64());
    }
}
public static class Native { [DllImport("kernel32.dll")] public static extern ulong GetTickCount64(); }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extern)。
