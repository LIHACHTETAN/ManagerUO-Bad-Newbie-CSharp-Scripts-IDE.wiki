[Українська](CSharp-Directive-Pragma) · [Русский](RU-CSharp-Directive-Pragma) · [English](EN-CSharp-Directive-Pragma) · [Deutsch](DE-CSharp-Directive-Pragma) · [Français](FR-CSharp-Directive-Pragma) · [Italiano](IT-CSharp-Directive-Pragma) · [Español](ES-CSharp-Directive-Pragma) · [繁體中文](ZH-TW-CSharp-Directive-Pragma) · [日本語](JA-CSharp-Directive-Pragma) · [한국어](KO-CSharp-Directive-Pragma)

# 診斷管理

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

警告禁用/恢復更改選定的警告。 checksum 指定生成源的调试信息的校验和。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#pragma warning disable CS0168
int unused;
#pragma warning restore CS0168
System.Console.WriteLine("Ready");
```

結果:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
#pragma warning disable CODE / restore CODE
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
        #pragma warning disable CS0168
        int unused;
        #pragma warning restore CS0168
        Console.WriteLine("Ready");
    }
}
```

## 範例2

```csharp
#pragma checksum "Generated.cs" "{8829d00f-11b8-4213-878b-770e8597ac16}" "00112233445566778899AABBCCDDEEFF"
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
        Console.WriteLine("Source mapped");
    }
}
```

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
