[Українська](CSharp-Keyword-else) · [Русский](RU-CSharp-Keyword-else) · [English](EN-CSharp-Keyword-else) · [Deutsch](DE-CSharp-Keyword-else) · [Français](FR-CSharp-Keyword-else) · [Italiano](IT-CSharp-Keyword-else) · [Español](ES-CSharp-Keyword-else) · [繁體中文](ZH-TW-CSharp-Keyword-else) · [日本語](JA-CSharp-Keyword-else) · [한국어](KO-CSharp-Keyword-else)

# C#: `else`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

이전 if의 잘못된 결과에 대한 분기를 설정합니다. 그렇지 않으면 다음 검사를 추가합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int health = 80;
if (health < 50) System.Console.WriteLine("Low");
else System.Console.WriteLine("Ready");
```

결과:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
if (condition) { ... } else { ... }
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
        int health = 80;
        if (health < 50) Console.WriteLine("Heal"); else Console.WriteLine("Ready");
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
        int level = 2;
        if (level == 0) Console.WriteLine("None");
        else if (level == 1) Console.WriteLine("Low");
        else Console.WriteLine("High");
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/selection-statements#the-if-statement).
