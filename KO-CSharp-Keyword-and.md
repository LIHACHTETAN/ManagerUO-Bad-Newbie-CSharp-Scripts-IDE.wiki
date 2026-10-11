[Українська](CSharp-Keyword-and) · [Русский](RU-CSharp-Keyword-and) · [English](EN-CSharp-Keyword-and) · [Deutsch](DE-CSharp-Keyword-and) · [Français](FR-CSharp-Keyword-and) · [Italiano](IT-CSharp-Keyword-and) · [Español](ES-CSharp-Keyword-and) · [繁體中文](ZH-TW-CSharp-Keyword-and) · [日本語](JA-CSharp-Keyword-and) · [한국어](KO-CSharp-Keyword-and)

# C#: `and`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

이미지 결합: 둘 다 일치해야 합니다. 이는 논리 연산자 &&가 아닌 패턴 결합자입니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

결과:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
value is pattern1 and pattern2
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
