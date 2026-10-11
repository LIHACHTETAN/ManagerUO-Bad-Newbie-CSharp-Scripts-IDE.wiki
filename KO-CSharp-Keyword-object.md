[Українська](CSharp-Keyword-object) · [Русский](RU-CSharp-Keyword-object) · [English](EN-CSharp-Keyword-object) · [Deutsch](DE-CSharp-Keyword-object) · [Français](FR-CSharp-Keyword-object) · [Italiano](IT-CSharp-Keyword-object) · [Español](ES-CSharp-Keyword-object) · [繁體中文](ZH-TW-CSharp-Keyword-object) · [日本語](JA-CSharp-Keyword-object) · [한국어](KO-CSharp-Keyword-object)

# C#: `object`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

기본 개체 유형 .NET. object에 할당되면 type 값이 패킹됩니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

결과:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
object value = 42;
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
        object value = 42;
        if (value is int number) Console.WriteLine(number + 1);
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
        object[] values = ["ore", 12, true];
        foreach (object value in values) Console.WriteLine(value.GetType().Name);
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
