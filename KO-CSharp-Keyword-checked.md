[Українська](CSharp-Keyword-checked) · [Русский](RU-CSharp-Keyword-checked) · [English](EN-CSharp-Keyword-checked) · [Deutsch](DE-CSharp-Keyword-checked) · [Français](FR-CSharp-Keyword-checked) · [Italiano](IT-CSharp-Keyword-checked) · [Español](ES-CSharp-Keyword-checked) · [繁體中文](ZH-TW-CSharp-Keyword-checked) · [日本語](JA-CSharp-Keyword-checked) · [한국어](KO-CSharp-Keyword-checked)

# C#: `checked`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

어휘 컨텍스트에서 정수 산술 및 해당 변환에 대한 오버플로 검사를 활성화합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
try { System.Console.WriteLine(checked(value + 1)); }
catch (System.OverflowException) { System.Console.WriteLine("Overflow"); }
```

결과:

```text
Overflow
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
checked(expression) / checked { ... }
```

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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
