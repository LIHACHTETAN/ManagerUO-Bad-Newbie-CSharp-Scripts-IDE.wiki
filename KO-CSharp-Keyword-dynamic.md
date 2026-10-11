[Українська](CSharp-Keyword-dynamic) · [Русский](RU-CSharp-Keyword-dynamic) · [English](EN-CSharp-Keyword-dynamic) · [Deutsch](DE-CSharp-Keyword-dynamic) · [Français](FR-CSharp-Keyword-dynamic) · [Italiano](IT-CSharp-Keyword-dynamic) · [Español](ES-CSharp-Keyword-dynamic) · [繁體中文](ZH-TW-CSharp-Keyword-dynamic) · [日本語](JA-CSharp-Keyword-dynamic) · [한국어](KO-CSharp-Keyword-dynamic)

# C#: `dynamic`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

실행될 때까지 지원되는 작업 선택을 지연합니다. 시작 시 멤버 누락 오류가 발생합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
dynamic text = "ore";
System.Console.WriteLine(text.ToUpperInvariant());
```

결과:

```text
ORE
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
dynamic value = expression;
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
        dynamic value = "ore";
        Console.WriteLine(value.ToUpperInvariant());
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
        dynamic value = new System.Dynamic.ExpandoObject();
        value.Name = "wood"; value.Count = 4;
        Console.WriteLine($"{value.Name}:{value.Count}");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
