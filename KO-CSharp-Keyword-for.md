[Українська](CSharp-Keyword-for) · [Русский](RU-CSharp-Keyword-for) · [English](EN-CSharp-Keyword-for) · [Deutsch](DE-CSharp-Keyword-for) · [Français](FR-CSharp-Keyword-for) · [Italiano](IT-CSharp-Keyword-for) · [Español](ES-CSharp-Keyword-for) · [繁體中文](ZH-TW-CSharp-Keyword-for) · [日本語](JA-CSharp-Keyword-for) · [한국어](KO-CSharp-Keyword-for)

# C#: `for`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

초기 작업, 조건 및 각 반복 후 작업이 포함된 루프입니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
    System.Console.WriteLine(i);
```

결과:

```text
0
1
2
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
for (int i = 0; i < count; i++) { ... }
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
        for (int i = 0; i < 3; i++) Console.WriteLine(i);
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
        int[] values = [4, 8, 12];
        for (int i = values.Length - 1; i >= 0; i--) Console.WriteLine(values[i]);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-for-statement).
