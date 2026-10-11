[Українська](CSharp-Directive-Region) · [Русский](RU-CSharp-Directive-Region) · [English](EN-CSharp-Directive-Region) · [Deutsch](DE-CSharp-Directive-Region) · [Français](FR-CSharp-Directive-Region) · [Italiano](IT-CSharp-Directive-Region) · [Español](ES-CSharp-Directive-Region) · [繁體中文](ZH-TW-CSharp-Directive-Region) · [日本語](JA-CSharp-Directive-Region) · [한국어](KO-CSharp-Directive-Region)

# コードの折りたたみ

[ディレクトリ C#](JA-CSharp-Complete-Reference) · [実践的な指導](JA-CSharp-Language-Manual)

エディターが折りたたむことができる領域を示します。新しいスコープは作成されず、実行時の動作には影響しません。

## 構文

```csharp
#region Name / #endregion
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
        #region Report
        int count = 3;
        Console.WriteLine(count);
        #endregion
    }
}
```

## 例 2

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
        Console.WriteLine(Reports.Format(5));
    }
}
public static class Reports {
#region Formatting
public static string Format(int count) => "Count=" + count;
#endregion
}
```

公式ソース: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives)。
