[Українська](CSharp-Keyword-void) · [Русский](RU-CSharp-Keyword-void) · [English](EN-CSharp-Keyword-void) · [Deutsch](DE-CSharp-Keyword-void) · [Français](FR-CSharp-Keyword-void) · [Italiano](IT-CSharp-Keyword-void) · [Español](ES-CSharp-Keyword-void) · [繁體中文](ZH-TW-CSharp-Keyword-void) · [日本語](JA-CSharp-Keyword-void) · [한국어](KO-CSharp-Keyword-void)

# C#: `void`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

이 메서드는 값을 반환하지 않습니다. 호출은 명령문으로 사용됩니다. return은 결과 없이 메서드를 종료합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Report() { System.Console.WriteLine("Ready"); }
Report();
```

결과:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
static void Report(string text) { ... }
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
        Reports.Show("Ready");
    }
}
public static class Reports { public static void Show(string text) { Console.WriteLine(text); } }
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
        Action<string> writer = Reports.Show;
        writer("Finished");
    }
}
public static class Reports { public static void Show(string text) { if (text.Length == 0) return; Console.WriteLine(text); } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/void).
