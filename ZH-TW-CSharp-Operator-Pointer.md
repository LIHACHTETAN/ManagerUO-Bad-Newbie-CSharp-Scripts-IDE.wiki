[Українська](CSharp-Operator-Pointer) · [Русский](RU-CSharp-Operator-Pointer) · [English](EN-CSharp-Operator-Pointer) · [Deutsch](DE-CSharp-Operator-Pointer) · [Français](FR-CSharp-Operator-Pointer) · [Italiano](IT-CSharp-Operator-Pointer) · [Español](ES-CSharp-Operator-Pointer) · [繁體中文](ZH-TW-CSharp-Operator-Pointer) · [日本語](JA-CSharp-Operator-Pointer) · [한국어](KO-CSharp-Operator-Pointer)

# 指針操作

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

& 取得位址，* 為指標命名，-> 存取指標目標的成員。需要不安全和記憶體壽命合規性。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
unsafe
{
    int value = 3;
    int* pointer = &value;
    *pointer = 7;
    System.Console.WriteLine(value);
}
```

請在專案中啟用 `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`。指標僅在所示範圍內有效。

結果:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
Type* pointer = &value; / *pointer / pointer->Member
```

## 範例1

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
        unsafe { int value = 3; int* pointer = &value; *pointer = 9; Console.WriteLine(value); }
    }
}
```

## 範例2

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
        unsafe { Point value = new() { X = 2 }; Point* pointer = &value; pointer->X += 5; Console.WriteLine(value.X); }
    }
}
public struct Point { public int X; }
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/pointer-related-operators)。
