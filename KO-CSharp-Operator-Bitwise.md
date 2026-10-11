[Українська](CSharp-Operator-Bitwise) · [Русский](RU-CSharp-Operator-Bitwise) · [English](EN-CSharp-Operator-Bitwise) · [Deutsch](DE-CSharp-Operator-Bitwise) · [Français](FR-CSharp-Operator-Bitwise) · [Italiano](IT-CSharp-Operator-Bitwise) · [Español](ES-CSharp-Operator-Bitwise) · [繁體中文](ZH-TW-CSharp-Operator-Bitwise) · [日本語](JA-CSharp-Operator-Bitwise) · [한국어](KO-CSharp-Operator-Bitwise)

# 비트와 산사태

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

정수 비트를 처리합니다. >> 서명된 경우 값은 부호를 저장합니다. >>> 부호 없는 제로 패딩 시프트를 수행합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int flags = 1 | 2;
System.Console.WriteLine(flags & 2);
```

결과:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
mask & flag / value << count / value >>> count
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
        int flags = 0b0101;
        Console.WriteLine($"{flags & 0b0011}:{flags | 0b0010}:{flags ^ 0b0001}:{~flags}");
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
        int value = -8;
        Console.WriteLine($"{value << 1}:{value >> 1}:{value >>> 1}");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/bitwise-and-shift-operators).
