[Українська](CSharp-Keyword-continue) · [Русский](RU-CSharp-Keyword-continue) · [English](EN-CSharp-Keyword-continue) · [Deutsch](DE-CSharp-Keyword-continue) · [Français](FR-CSharp-Keyword-continue) · [Italiano](IT-CSharp-Keyword-continue) · [Español](ES-CSharp-Keyword-continue) · [繁體中文](ZH-TW-CSharp-Keyword-continue) · [日本語](JA-CSharp-Keyword-continue) · [한국어](KO-CSharp-Keyword-continue)

# C#: `continue`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

현재 반복의 나머지 부분을 건너뛰고 다음 반복으로 이동합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
{
    if (i == 1) continue;
    System.Console.WriteLine(i);
}
```

결과:

```text
0
2
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
continue;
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
        for (int i = 0; i < 6; i++) { if (i % 2 == 0) continue; Console.WriteLine(i); }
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
        foreach (string name in new[] { "", "ore", " " }) { if (string.IsNullOrWhiteSpace(name)) continue; Console.WriteLine(name); }
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-continue-statement).
