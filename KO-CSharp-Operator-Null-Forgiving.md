[Українська](CSharp-Operator-Null-Forgiving) · [Русский](RU-CSharp-Operator-Null-Forgiving) · [English](EN-CSharp-Operator-Null-Forgiving) · [Deutsch](DE-CSharp-Operator-Null-Forgiving) · [Français](FR-CSharp-Operator-Null-Forgiving) · [Italiano](IT-CSharp-Operator-Null-Forgiving) · [Español](ES-CSharp-Operator-Null-Forgiving) · [繁體中文](ZH-TW-CSharp-Operator-Null-Forgiving) · [日本語](JA-CSharp-Operator-Null-Forgiving) · [한국어](KO-CSharp-Operator-Null-Forgiving)

# Null 허용 경고 억제

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

표현식이 비null로 처리됨을 null 허용 분석에 알립니다. 값을 확인하지 않으며 NullReferenceException로부터 보호하지 않습니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = "ore";
System.Console.WriteLine(name!.Length);
```

결과:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
possiblyNull!.Member
```

## 예시 1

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
        string? text = "ore";
        Console.WriteLine(text!.Length);
    }
}
```

## 예시 2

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
        Dictionary<string, string> values = new() { ["name"] = "Archer" };
        values.TryGetValue("name", out string? name);
        Console.WriteLine(name!.ToUpperInvariant());
    }
}
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-forgiving).
