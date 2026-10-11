[Українська](CSharp-Directive-Region) · [Русский](RU-CSharp-Directive-Region) · [English](EN-CSharp-Directive-Region) · [Deutsch](DE-CSharp-Directive-Region) · [Français](FR-CSharp-Directive-Region) · [Italiano](IT-CSharp-Directive-Region) · [Español](ES-CSharp-Directive-Region) · [繁體中文](ZH-TW-CSharp-Directive-Region) · [日本語](JA-CSharp-Directive-Region) · [한국어](KO-CSharp-Directive-Region)

# 코드 접기

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

편집기가 축소할 수 있는 영역을 나타냅니다. 새 범위를 생성하지 않으며 런타임 동작에 영향을 주지 않습니다.

## 통사론

```csharp
#region Name / #endregion
```

## 예시 1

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

## 예시 2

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

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
