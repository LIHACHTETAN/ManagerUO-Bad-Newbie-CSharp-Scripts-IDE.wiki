[Українська](CSharp-Directive-Define) · [Русский](RU-CSharp-Directive-Define) · [English](EN-CSharp-Directive-Define) · [Deutsch](DE-CSharp-Directive-Define) · [Français](FR-CSharp-Directive-Define) · [Italiano](IT-CSharp-Directive-Define) · [Español](ES-CSharp-Directive-Define) · [繁體中文](ZH-TW-CSharp-Directive-Define) · [日本語](JA-CSharp-Directive-Define) · [한국어](KO-CSharp-Directive-Define)

# 기호 컴파일

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

#define은 지역 문자를 선언하고 #undef는 이를 재정의합니다. 지시문은 첫 번째 일반 파일 토큰 앞에 배치됩니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#undef REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

결과:

```text
Disabled
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
#define NAME / #undef NAME
```

## 예시 1

```csharp
#define REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #endif
    }
}
```

## 예시 2

```csharp
#define REPORT
#undef REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #else
        Console.WriteLine("Disabled");
        #endif
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
