[Українська](CSharp-Keyword-allows) · [Русский](RU-CSharp-Keyword-allows) · [English](EN-CSharp-Keyword-allows) · [Deutsch](DE-CSharp-Keyword-allows) · [Français](FR-CSharp-Keyword-allows) · [Italiano](IT-CSharp-Keyword-allows) · [Español](ES-CSharp-Keyword-allows) · [繁體中文](ZH-TW-CSharp-Keyword-allows) · [日本語](JA-CSharp-Keyword-allows) · [한국어](KO-CSharp-Keyword-allows)

# C#: `allows`

[핸드북 C#](KO-CSharp-Complete-Reference) · [실용 가이드](KO-CSharp-Language-Manual)

ref struct 제한 제한 허용을 사용하면 ref struct를 제네릭 형식이나 메서드에 대한 인수로 전달할 수 있습니다. 각 인수가 ref 구조체일 필요는 없습니다. 이러한 T가 있는 코드는 링크 안전 규칙을 따라야 하며 복싱을 수행할 수 없습니다. 제한 방지는 다른 제한 사항 뒤에 작성됩니다.






<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Ignore<T>(T value) where T : allows ref struct { }
System.Span<int> values = stackalloc int[2];
Ignore(values);
System.Console.WriteLine(values.Length);
```

결과:

```text
2
```

<!-- SIMPLE-CSharp-END -->

## 통사론

```csharp
static int Measure<T>(T value) where T : IMeasured, allows ref struct;
static void Reset<T>(scoped ref T value) where T : allows ref struct;
```

## 박싱이 없는 참조 구조체에 대한 인터페이스 계약

```csharp
using System;

public interface IMeasured { int Length { get; } }
public readonly ref struct NumberView : IMeasured
{
    private readonly ReadOnlySpan<int> values;
    public NumberView(ReadOnlySpan<int> values) => this.values = values;
    public int Length => values.Length;
}
internal static class Program
{
    public static void Main()
    {
        ReadOnlySpan<int> values = stackalloc int[] { 4, 8, 15 };
        var view = new NumberView(values);
        Console.WriteLine(Measure(view));
    }
    private static int Measure<T>(T value) where T : IMeasured, allows ref struct
        => value.Length;
}
```

결과:

```text
3
```

## Span 및 일반번호에 대한 재설정 기능 1개

```csharp
using System;

internal static class Program
{
    public static void Main()
    {
        Span<int> scratch = stackalloc int[] { 1, 2, 3 };
        int counter = 7;
        Reset(ref scratch);
        Reset(ref counter);
        Console.WriteLine($"Span length: {scratch.Length}; counter: {counter}");
    }
    private static void Reset<T>(scoped ref T value) where T : allows ref struct
        => value = default!;
}
```

결과:

```text
Span length: 0; counter: 0
```

공식 출처: [Microsoft 학습](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
