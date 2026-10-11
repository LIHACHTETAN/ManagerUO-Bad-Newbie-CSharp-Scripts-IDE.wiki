[Українська](CSharp-Keyword-where-generic-type-constraint) · [Русский](RU-CSharp-Keyword-where-generic-type-constraint) · [English](EN-CSharp-Keyword-where-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-where-generic-type-constraint) · [Français](FR-CSharp-Keyword-where-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-where-generic-type-constraint) · [Español](ES-CSharp-Keyword-where-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-where-generic-type-constraint) · [日本語](JA-CSharp-Keyword-where-generic-type-constraint) · [한국어](KO-CSharp-Keyword-where-generic-type-constraint)

# C#: `where` — 유형 매개변수 제한

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

유형 매개변수 요구사항(기본 클래스, 인터페이스, 클래스/구조체, new(), notnull, unmanaged 및 기타 허용되는 조합)을 지정합니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Create<T>() where T : new() => new T();
System.Console.WriteLine(Create<Item>().Name);
class Item { public string Name => "Ore"; }
```

결과:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
where T : constraint1, constraint2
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
        Counter counter = Factory.Create<Counter>();
        Console.WriteLine(counter.Value);
    }
}
public class Counter { public int Value => 7; }
public static class Factory { public static T Create<T>() where T : class, new() => new T(); }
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
        Console.WriteLine(Values.Sum<Number>());
    }
}
public interface IValue { int Value { get; } }
public readonly struct Number : IValue { public int Value => 5; }
public static class Values { public static int Sum<T>() where T : struct, IValue { T value = new(); return value.Value; } }
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
