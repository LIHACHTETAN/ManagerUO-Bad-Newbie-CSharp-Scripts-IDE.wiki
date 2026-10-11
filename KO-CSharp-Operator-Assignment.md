[Українська](CSharp-Operator-Assignment) · [Русский](RU-CSharp-Operator-Assignment) · [English](EN-CSharp-Operator-Assignment) · [Deutsch](DE-CSharp-Operator-Assignment) · [Français](FR-CSharp-Operator-Assignment) · [Italiano](IT-CSharp-Operator-Assignment) · [Español](ES-CSharp-Operator-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Assignment) · [日本語](JA-CSharp-Operator-Assignment) · [한국어](KO-CSharp-Operator-Assignment)

# 인가

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

변수 또는 쓰기 가능한 멤버에 값을 저장합니다. 복합형은 연산을 적용하고 좌변의 계산을 중복하지 않고 결과를 기록한다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

결과:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
value = expression / value += amount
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
        int value = 10;
        value += 5; value -= 2; value *= 3; value /= 2; value %= 7;
        Console.WriteLine(value);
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
        int mask = 0b0011;
        mask |= 0b0100; mask &= 0b0111; mask ^= 0b0001;
        mask <<= 2; mask >>= 1; mask >>>= 1;
        Console.WriteLine(mask);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/assignment-operator).
