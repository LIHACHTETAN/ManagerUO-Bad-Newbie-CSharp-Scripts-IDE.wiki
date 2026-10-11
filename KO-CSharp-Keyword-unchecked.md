[Українська](CSharp-Keyword-unchecked) · [Русский](RU-CSharp-Keyword-unchecked) · [English](EN-CSharp-Keyword-unchecked) · [Deutsch](DE-CSharp-Keyword-unchecked) · [Français](FR-CSharp-Keyword-unchecked) · [Italiano](IT-CSharp-Keyword-unchecked) · [Español](ES-CSharp-Keyword-unchecked) · [繁體中文](ZH-TW-CSharp-Keyword-unchecked) · [日本語](JA-CSharp-Keyword-unchecked) · [한국어](KO-CSharp-Keyword-unchecked)

# C#: `unchecked`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

일치하는 정수 오버플로 검사를 비활성화합니다. 결과는 유형 범위로 잘립니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
System.Console.WriteLine(unchecked(value + 1));
```

결과:

```text
-2147483648
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
unchecked(expression) / unchecked { ... }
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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
