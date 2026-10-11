[Українська](CSharp-Keyword-while) · [Русский](RU-CSharp-Keyword-while) · [English](EN-CSharp-Keyword-while) · [Deutsch](DE-CSharp-Keyword-while) · [Français](FR-CSharp-Keyword-while) · [Italiano](IT-CSharp-Keyword-while) · [Español](ES-CSharp-Keyword-while) · [繁體中文](ZH-TW-CSharp-Keyword-while) · [日本語](JA-CSharp-Keyword-while) · [한국어](KO-CSharp-Keyword-while)

# C#: `while`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

각 반복 전에 조건을 확인하므로 본문이 한 번 실행되지 않을 수 있습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 0;
while (count < 2) System.Console.WriteLine(count++);
```

결과:

```text
0
1
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
while (condition) { ... }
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
        int count = 0;
        while (count < 3) { Console.WriteLine(count); count++; }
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
        Queue<string> queue = new(["A", "B"]);
        while (queue.TryDequeue(out string? value)) Console.WriteLine(value);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-while-statement).
