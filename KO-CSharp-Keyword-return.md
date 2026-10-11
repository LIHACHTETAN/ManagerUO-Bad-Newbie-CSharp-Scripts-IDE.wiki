[Українська](CSharp-Keyword-return) · [Русский](RU-CSharp-Keyword-return) · [English](EN-CSharp-Keyword-return) · [Deutsch](DE-CSharp-Keyword-return) · [Français](FR-CSharp-Keyword-return) · [Italiano](IT-CSharp-Keyword-return) · [Español](ES-CSharp-Keyword-return) · [繁體中文](ZH-TW-CSharp-Keyword-return) · [日本語](JA-CSharp-Keyword-return) · [한국어](KO-CSharp-Keyword-return)

# C#: `return`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

현재 메서드나 함수를 종료합니다. void 메소드가 아닌 메소드에 대한 결과를 반환합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) { return value * 2; }
System.Console.WriteLine(Double(4));
```

결과:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
return; / return expression; / return ref variable;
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
        Console.WriteLine(Functions.Double(4));
    }
}
public static class Functions { public static int Double(int value) { return value * 2; } }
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
        Functions.Report("");
        Functions.Report("Ready");
    }
}
public static class Functions { public static void Report(string value) { if (value.Length == 0) return; Console.WriteLine(value); } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-return-statement).
