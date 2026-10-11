[Українська](CSharp-Keyword-decimal) · [Русский](RU-CSharp-Keyword-decimal) · [English](EN-CSharp-Keyword-decimal) · [Deutsch](DE-CSharp-Keyword-decimal) · [Français](FR-CSharp-Keyword-decimal) · [Italiano](IT-CSharp-Keyword-decimal) · [Español](ES-CSharp-Keyword-decimal) · [繁體中文](ZH-TW-CSharp-Keyword-decimal) · [日本語](JA-CSharp-Keyword-decimal) · [한국어](KO-CSharp-Keyword-decimal)

# C#: `decimal`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

소수 표현이 중요한 계산을 위한 소수입니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
decimal amount = 12.5M;
var result = amount + 2;
System.Console.WriteLine(result.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

결과:

```text
14.5
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
decimal value = 12.5M;
```

변수의 유형에 따라 산술의 범위와 규칙이 결정됩니다. 정수의 오버플로를 확인하려면 selected를 사용하세요. 텍스트 변환 — TryParse.

## 예시 1: 기본 형태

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
        decimal first = 12.5M;
        decimal second = 2;
        Console.WriteLine(first + second);
    }
}
```

## 예 2: 또 다른 실제 형식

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
        decimal[] values = [12.5M, 2, 3];
        foreach (decimal value in values) Console.WriteLine(value);
        Console.WriteLine(decimal.MaxValue);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
