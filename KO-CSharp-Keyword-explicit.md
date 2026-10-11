[Українська](CSharp-Keyword-explicit) · [Русский](RU-CSharp-Keyword-explicit) · [English](EN-CSharp-Keyword-explicit) · [Deutsch](DE-CSharp-Keyword-explicit) · [Français](FR-CSharp-Keyword-explicit) · [Italiano](IT-CSharp-Keyword-explicit) · [Español](ES-CSharp-Keyword-explicit) · [繁體中文](ZH-TW-CSharp-Keyword-explicit) · [日本語](JA-CSharp-Keyword-explicit) · [한국어](KO-CSharp-Keyword-explicit)

# C#: `explicit`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

명시적 캐스트가 필요한 사용자 지정 변환을 선언합니다. 데이터가 손실되거나 로그인이 확인될 수 있습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = (Count)7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static explicit operator Count(int value) => new(value);
}
```

결과:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
public static explicit operator Target(Source value) => ...;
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
        Distance distance = 12;
        Console.WriteLine((int)distance);
    }
}
public readonly record struct Distance(int Value) { public static implicit operator Distance(int value) => new(value); public static explicit operator int(Distance value) => value.Value; }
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
        Label label = "ore";
        Console.WriteLine((string)label);
    }
}
public readonly record struct Label(string Text) { public static implicit operator Label(string text) => new(text); public static explicit operator string(Label label) => label.Text; }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
