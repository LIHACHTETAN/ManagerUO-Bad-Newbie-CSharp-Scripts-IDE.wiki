[Українська](CSharp-Keyword-foreach) · [Русский](RU-CSharp-Keyword-foreach) · [English](EN-CSharp-Keyword-foreach) · [Deutsch](DE-CSharp-Keyword-foreach) · [Français](FR-CSharp-Keyword-foreach) · [Italiano](IT-CSharp-Keyword-foreach) · [Español](ES-CSharp-Keyword-foreach) · [繁體中文](ZH-TW-CSharp-Keyword-foreach) · [日本語](JA-CSharp-Keyword-foreach) · [한국어](KO-CSharp-Keyword-foreach)

# C#: `foreach`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

시퀀스 요소를 반복합니다. wait foreach는 비동기 시퀀스를 읽습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string[] names = ["ore", "wood"];
foreach (string name in names) System.Console.WriteLine(name);
```

결과:

```text
ore
wood
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
foreach (var item in items) { ... }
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
        string[] names = ["ore", "wood"];
        foreach (string name in names) Console.WriteLine(name);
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
        Dictionary<string, int> counts = new() { ["ore"] = 5, ["wood"] = 3 };
        foreach (var (name, count) in counts) Console.WriteLine($"{name}={count}");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-foreach-statement).
