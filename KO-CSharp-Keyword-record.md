[Українська](CSharp-Keyword-record) · [Русский](RU-CSharp-Keyword-record) · [English](EN-CSharp-Keyword-record) · [Deutsch](DE-CSharp-Keyword-record) · [Français](FR-CSharp-Keyword-record) · [Italiano](IT-CSharp-Keyword-record) · [Español](ES-CSharp-Keyword-record) · [繁體中文](ZH-TW-CSharp-Keyword-record) · [日本語](JA-CSharp-Keyword-record) · [한국어](KO-CSharp-Keyword-record)

# C#: `record`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

값, 형식 및 지원을 기준으로 생성된 비교를 사용하여 유형을 선언합니다. 레코드 클래스 - 참조; 레코드 구조체 — 값 type.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var first = new Item("ore");
var second = new Item("ore");
System.Console.WriteLine(first == second);
record Item(string Name);
```

결과:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
record Person(string Name); / readonly record struct Point(int X, int Y);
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
        Person first = new("Archer");
        Person second = new("Archer");
        Console.WriteLine(first == second);
    }
}
public record Person(string Name);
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
        Point start = new(2, 3);
        Point next = start with { X = 8 };
        Console.WriteLine($"{start} -> {next}");
    }
}
public readonly record struct Point(int X, int Y);
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/types/records).
