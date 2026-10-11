[Українська](CSharp-Operator-Index-Range) · [Русский](RU-CSharp-Operator-Index-Range) · [English](EN-CSharp-Operator-Index-Range) · [Deutsch](DE-CSharp-Operator-Index-Range) · [Français](FR-CSharp-Operator-Index-Range) · [Italiano](IT-CSharp-Operator-Index-Range) · [Español](ES-CSharp-Operator-Index-Range) · [繁體中文](ZH-TW-CSharp-Operator-Index-Range) · [日本語](JA-CSharp-Operator-Index-Range) · [한국어](KO-CSharp-Operator-Index-Range)

# 끝 인덱스 및 범위

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

^1는 마지막 요소를 나타냅니다. 범위에는 오른쪽 테두리가 제외됩니다. .. unbounded는 지원되는 전체 객체를 의미합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [10, 20, 30];
System.Console.WriteLine(values[^1]);
System.Console.WriteLine(string.Join(",", values[..2]));
```

결과:

```text
30
10,20
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
items[^1] / items[start..end]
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
        int[] values = [10, 20, 30, 40];
        Console.WriteLine(values[^1]);
        Console.WriteLine(string.Join(",", values[1..3]));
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
        string name = "archer";
        Console.WriteLine(name[..3]);
        Console.WriteLine(name[^2..]);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#range-operator-).
