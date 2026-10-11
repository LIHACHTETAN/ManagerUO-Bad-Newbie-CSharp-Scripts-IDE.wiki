[Українська](CSharp-Keyword-catch) · [Русский](RU-CSharp-Keyword-catch) · [English](EN-CSharp-Keyword-catch) · [Deutsch](DE-CSharp-Keyword-catch) · [Français](FR-CSharp-Keyword-catch) · [Italiano](IT-CSharp-Keyword-catch) · [Español](ES-CSharp-Keyword-catch) · [繁體中文](ZH-TW-CSharp-Keyword-catch) · [日本語](JA-CSharp-Keyword-catch) · [한국어](KO-CSharp-Keyword-catch)

# C#: `catch`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

적절한 유형의 예외를 처리합니다. 언제 예외를 필터링할 수 있나요?






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { int.Parse("not a number"); }
catch (System.FormatException) { System.Console.WriteLine("Invalid"); }
```

결과:

```text
Invalid
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
catch (Exception error) when (condition) { ... }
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
        try { int number = int.Parse("invalid"); Console.WriteLine(number); }
        catch (FormatException error) { Console.WriteLine(error.Message); }
        finally { Console.WriteLine("Finished"); }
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
        try { Validation.Positive(-1); }
        catch (ArgumentOutOfRangeException error) when (error.ParamName == "value") { Console.WriteLine("Negative value"); }
        finally { Console.WriteLine("Cleanup"); }
    }
}
public static class Validation { public static void Positive(int value) { if (value < 0) throw new ArgumentOutOfRangeException(nameof(value)); } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-catch-statement).
