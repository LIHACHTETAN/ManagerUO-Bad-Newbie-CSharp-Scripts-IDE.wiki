[Українська](CSharp-Keyword-not) · [Русский](RU-CSharp-Keyword-not) · [English](EN-CSharp-Keyword-not) · [Deutsch](DE-CSharp-Keyword-not) · [Français](FR-CSharp-Keyword-not) · [Italiano](IT-CSharp-Keyword-not) · [Español](ES-CSharp-Keyword-not) · [繁體中文](ZH-TW-CSharp-Keyword-not) · [日本語](JA-CSharp-Keyword-not) · [한국어](KO-CSharp-Keyword-not)

# C#: `not`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

이미지 일치를 거부합니다. and 및 or보다 우선순위가 높습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name is not null);
```

결과:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
value is not pattern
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
