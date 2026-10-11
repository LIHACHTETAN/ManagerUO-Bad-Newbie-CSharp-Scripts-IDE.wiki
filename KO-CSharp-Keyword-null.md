[Українська](CSharp-Keyword-null) · [Русский](RU-CSharp-Keyword-null) · [English](EN-CSharp-Keyword-null) · [Deutsch](DE-CSharp-Keyword-null) · [Français](FR-CSharp-Keyword-null) · [Italiano](IT-CSharp-Keyword-null) · [Español](ES-CSharp-Keyword-null) · [繁體中文](ZH-TW-CSharp-Keyword-null) · [日本語](JA-CSharp-Keyword-null) · [한국어](KO-CSharp-Keyword-null)

# C#: `null`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

참조가 누락되었거나 Null 허용 값이 있습니다. 빈 문자열이나 숫자가 아닙니다 0.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

결과:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
string? text = null;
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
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
        int? amount = null;
        Console.WriteLine(amount.HasValue);
        amount = 5;
        Console.WriteLine(amount.GetValueOrDefault());
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null).
