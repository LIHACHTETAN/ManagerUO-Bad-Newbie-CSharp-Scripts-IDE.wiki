[Українська](CSharp-Keyword-int) · [Русский](RU-CSharp-Keyword-int) · [English](EN-CSharp-Keyword-int) · [Deutsch](DE-CSharp-Keyword-int) · [Français](FR-CSharp-Keyword-int) · [Italiano](IT-CSharp-Keyword-int) · [Español](ES-CSharp-Keyword-int) · [繁體中文](ZH-TW-CSharp-Keyword-int) · [日本語](JA-CSharp-Keyword-int) · [한국어](KO-CSharp-Keyword-int)

# C#: `int`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

부호 있는 32비트 정수; 카운터의 일반적인 선택입니다.

## 통사론

```csharp
int value = 120;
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
        int first = 120;
        int second = 2;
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
        int[] values = [120, 2, 3];
        foreach (int value in values) Console.WriteLine(value);
        Console.WriteLine(int.MaxValue);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
