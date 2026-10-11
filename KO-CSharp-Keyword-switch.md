[Українська](CSharp-Keyword-switch) · [Русский](RU-CSharp-Keyword-switch) · [English](EN-CSharp-Keyword-switch) · [Deutsch](DE-CSharp-Keyword-switch) · [Français](FR-CSharp-Keyword-switch) · [Italiano](IT-CSharp-Keyword-switch) · [Español](ES-CSharp-Keyword-switch) · [繁體中文](ZH-TW-CSharp-Keyword-switch) · [日本語](JA-CSharp-Keyword-switch) · [한국어](KO-CSharp-Keyword-switch)

# C#: `switch`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

값이나 이미지로 가지를 선택합니다. 스위치 표현식은 결과를 반환합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int state = 1;
switch (state)
{
    case 1: System.Console.WriteLine("Ready"); break;
    default: System.Console.WriteLine("Unknown"); break;
}
```

결과:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        object value = 12;
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression).
