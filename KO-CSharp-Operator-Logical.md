[Українська](CSharp-Operator-Logical) · [Русский](RU-CSharp-Operator-Logical) · [English](EN-CSharp-Operator-Logical) · [Deutsch](DE-CSharp-Operator-Logical) · [Français](FR-CSharp-Operator-Logical) · [Italiano](IT-CSharp-Operator-Logical) · [Español](ES-CSharp-Operator-Logical) · [繁體中文](ZH-TW-CSharp-Operator-Logical) · [日本語](JA-CSharp-Operator-Logical) · [한국어](KO-CSharp-Operator-Logical)

# 논리 연산

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

&& 및 || 올바른 부분을 놓칠 수 있습니다. & 및 | 둘 다 계산해 보세요. ! 부정, ^는 논리값의 차이를 확인합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
bool ready = true;
bool stopped = false;
System.Console.WriteLine(ready && !stopped);
```

결과:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
!condition / left && right / left || right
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
        bool ready = true, blocked = false;
        Console.WriteLine($"{!blocked}:{ready && !blocked}:{ready || blocked}:{ready ^ blocked}");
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
        int calls = 0;
        bool Check() { calls++; return true; }
        bool shortResult = false && Check();
        bool fullResult = false & Check();
        Console.WriteLine($"{shortResult}:{fullResult}:{calls}");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators).
