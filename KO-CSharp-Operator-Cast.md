[Українська](CSharp-Operator-Cast) · [Русский](RU-CSharp-Operator-Cast) · [English](EN-CSharp-Operator-Cast) · [Deutsch](DE-CSharp-Operator-Cast) · [Français](FR-CSharp-Operator-Cast) · [Italiano](IT-CSharp-Operator-Cast) · [Español](ES-CSharp-Operator-Cast) · [繁體中文](ZH-TW-CSharp-Operator-Cast) · [日本語](JA-CSharp-Operator-Cast) · [한국어](KO-CSharp-Operator-Cast)

# 명시적 변환

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

명시적 변환, 특히 숫자, 참조 캐스트 또는 사용자 정의 명시적 연산자를 요청합니다. 불가능한 참조 캐스트로 인해 예외가 발생합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double value = 3.9;
System.Console.WriteLine((int)value);
```

결과:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
(TargetType)value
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
        double value = 12.75;
        int whole = (int)value;
        Console.WriteLine(whole);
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
        object value = "ore";
        string name = (string)value;
        Console.WriteLine(name.Length);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression).
