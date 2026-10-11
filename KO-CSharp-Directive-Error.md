[Українська](CSharp-Directive-Error) · [Русский](RU-CSharp-Directive-Error) · [English](EN-CSharp-Directive-Error) · [Deutsch](DE-CSharp-Directive-Error) · [Français](FR-CSharp-Directive-Error) · [Italiano](IT-CSharp-Directive-Error) · [Español](ES-CSharp-Directive-Error) · [繁體中文](ZH-TW-CSharp-Directive-Error) · [日本語](JA-CSharp-Directive-Error) · [한국어](KO-CSharp-Directive-Error)

# 명백한 컴파일 오류

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

지시문이 활성 분기에 속하는 경우 작성자 오류로 컴파일을 중지합니다. 예시는 의도적인 거부 조건을 보여줍니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define CONFIGURED
#if !CONFIGURED
#error Missing configuration
#endif
System.Console.WriteLine("Configured");
```

이 예제는 컴파일됩니다. CONFIGURED가 정의되어 #error 분기가 비활성화됩니다. 아래의 의도적으로 실패하는 예제는 계속 표시됩니다.

결과:

```text
Configured
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
#error message
```

이러한 예제는 의도적으로 컴파일되지 않습니다. 원하는 구성을 설정한 후 버그를 제거하거나 비활성 분기로 이동합니다.

**상태: 고의적인 컴파일 오류입니다.**

## 예시 1

```csharp
#error Missing required configuration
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
        Console.WriteLine("Never reached");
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
        #if !CONFIGURED
        #error Define CONFIGURED before compiling
        #endif
        Console.WriteLine("Configured");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
