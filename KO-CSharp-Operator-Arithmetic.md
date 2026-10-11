[Українська](CSharp-Operator-Arithmetic) · [Русский](RU-CSharp-Operator-Arithmetic) · [English](EN-CSharp-Operator-Arithmetic) · [Deutsch](DE-CSharp-Operator-Arithmetic) · [Français](FR-CSharp-Operator-Arithmetic) · [Italiano](IT-CSharp-Operator-Arithmetic) · [Español](ES-CSharp-Operator-Arithmetic) · [繁體中文](ZH-TW-CSharp-Operator-Arithmetic) · [日本語](JA-CSharp-Operator-Arithmetic) · [한국어](KO-CSharp-Operator-Arithmetic)

# 산수

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

합계, 차이, 곱, 몫, 나머지를 계산합니다. 정수 나누기는 소수 부분을 버립니다. 단항 +/−는 부호를 설정합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(7 / 2);
double quotient = 7.0 / 2;
System.Console.WriteLine(quotient.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

결과:

```text
3
3.5
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
left + right / left % right / -value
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
        int left = 17, right = 5;
        Console.WriteLine($"{left + right}:{left - right}:{left * right}:{left / right}:{left % right}");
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
        double value = 17.0 / 5.0;
        Console.WriteLine($"{+value}:{-value}:{Math.Round(value, 2)}");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators).
