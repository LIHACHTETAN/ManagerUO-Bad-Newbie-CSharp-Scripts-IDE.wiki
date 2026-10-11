[Українська](CSharp-Keyword-finally) · [Русский](RU-CSharp-Keyword-finally) · [English](EN-CSharp-Keyword-finally) · [Deutsch](DE-CSharp-Keyword-finally) · [Français](FR-CSharp-Keyword-finally) · [Italiano](IT-CSharp-Keyword-finally) · [Español](ES-CSharp-Keyword-finally) · [繁體中文](ZH-TW-CSharp-Keyword-finally) · [日本語](JA-CSharp-Keyword-finally) · [한국어](KO-CSharp-Keyword-finally)

# C#: `finally`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

특히 예외가 발생하는 동안 try 종료 시 최종 작업을 수행합니다. 충돌 발생 시 보장되지 않습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { System.Console.WriteLine("Work"); }
finally { System.Console.WriteLine("Cleanup"); }
```

결과:

```text
Work
Cleanup
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
finally { ... }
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

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-finally-statement).
