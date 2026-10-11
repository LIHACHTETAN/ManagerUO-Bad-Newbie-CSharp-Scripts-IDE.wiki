[Українська](CSharp-Keyword-ulong) · [Русский](RU-CSharp-Keyword-ulong) · [English](EN-CSharp-Keyword-ulong) · [Deutsch](DE-CSharp-Keyword-ulong) · [Français](FR-CSharp-Keyword-ulong) · [Italiano](IT-CSharp-Keyword-ulong) · [Español](ES-CSharp-Keyword-ulong) · [繁體中文](ZH-TW-CSharp-Keyword-ulong) · [日本語](JA-CSharp-Keyword-ulong) · [한국어](KO-CSharp-Keyword-ulong)

# C#: `ulong`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

부호 없는 64비트 정수입니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ulong amount = 12UL;
System.Console.WriteLine(amount + 2);
```

결과:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
ulong value = 120UL;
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
        ulong first = 120UL;
        ulong second = 2;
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
        ulong[] values = [120UL, 2, 3];
        foreach (ulong value in values) Console.WriteLine(value);
        Console.WriteLine(ulong.MaxValue);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
