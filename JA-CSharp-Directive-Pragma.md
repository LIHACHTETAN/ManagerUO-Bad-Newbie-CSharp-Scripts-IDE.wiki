[Українська](CSharp-Directive-Pragma) · [Русский](RU-CSharp-Directive-Pragma) · [English](EN-CSharp-Directive-Pragma) · [Deutsch](DE-CSharp-Directive-Pragma) · [Français](FR-CSharp-Directive-Pragma) · [Italiano](IT-CSharp-Directive-Pragma) · [Español](ES-CSharp-Directive-Pragma) · [繁體中文](ZH-TW-CSharp-Directive-Pragma) · [日本語](JA-CSharp-Directive-Pragma) · [한국어](KO-CSharp-Directive-Pragma)

# 診断の管理

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

警告の無効化/復元は、選択した警告を変更します。 checksum は、生成されたソースのデバッグ情報のチェックサムを指定します。






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

## 構文

```csharp
#pragma warning disable CODE / restore CODE
```

## 例 1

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

## 例 2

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

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
