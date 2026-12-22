[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# 예제로 보는 C# 14

[실무 가이드](KO-CSharp-Language-Manual) · [실무 가이드](KO-CSharp-Practical-Guide) · [게임 API](KO-Runtime-API-Alphabetical-Index)

이 예제는 C# 14와 .NET 10을 대상으로 합니다. 각 블록은 독립된 `.cs` 파일로 저장하세요. SDK가 업데이트된 뒤에도 언어 버전을 고정해야 한다면 SDK 프로젝트에 `LangVersion`을 지정하세요. 스크립트 엔진에서 지원하는 구문은 함께 제공되는 Roslyn 컴파일러에 따라 결정됩니다.

- [확장 멤버](KO-CSharp-14-Examples#extension-members)
- [?.를 통한 조건부 대입](KO-CSharp-14-Examples#conditional-assignment)
- [열린 제네릭 형식의 nameof](KO-CSharp-14-Examples#nameof-generics)
- [ReadOnlySpan 형식 추론](KO-CSharp-14-Examples#span-inference)
- [람다 매개 변수 한정자](KO-CSharp-14-Examples#lambda-parameters)
- [field를 사용하는 속성](KO-CSharp-14-Examples#field-backed-properties)
- [부분 생성자와 이벤트](KO-CSharp-14-Examples#partial-members)
- [사용자 정의 복합 대입](KO-CSharp-14-Examples#compound-operators)
- [파일 기반 SDK 앱](KO-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## 확장 멤버

`extension` 블록은 기존 형식에 계산 속성이나 메서드를 추가합니다. 예제에는 비어 있지 않은 배열을 전달하세요. 실제 상태를 바꾸려면 해당 형식의 고유 API를 사용합니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(3.Twice);

public static class NumberExtensions
{
    extension(int value)
    {
        public int Twice => value * 2;
    }
}
```

출력

```text
6
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

Console.WriteLine(new[] { 4, 8, 12 }.Middle);

public static class Measurements
{
    extension(int[] values)
    {
        public int Middle => values[values.Length / 2];
    }
}
```

출력

```text
8
```

<a id="conditional-assignment"></a>

## ?.를 통한 조건부 대입

대상이 없을 수도 있는 경우에 사용합니다. 대상이 `null`이면 오른쪽은 평가되지 않습니다. 대상이 없을 때 별도 동작 또는 메시지가 필요하면 명시적으로 확인합니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
Counter? counter = null;
counter?.Value = 9;
System.Console.WriteLine(counter?.Value ?? 0);

sealed class Counter
{
    public int Value { get; set; }
}
```

출력

```text
0
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

Counter? absent = null;
var present = new Counter();
int reads = 0;

absent?.Count = ++reads;
present?.Count += ++reads;
Console.WriteLine($"{reads}, {present?.Count}");

sealed class Counter
{
    public int Count { get; set; }
}
```

출력

```text
1, 1
```

<a id="nameof-generics"></a>

## 열린 제네릭 형식의 nameof

리팩터링할 때 식별자와 함께 바뀌어야 하는 레이블에는 `nameof`를 사용합니다. 매개 변수가 두 개인 열린 형식은 `<,>`의 두 인수 자리를 모두 비워 둡니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

출력

```text
List
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

출력

```text
Dictionary
```

<a id="span-inference"></a>

## ReadOnlySpan 형식 추론

`ReadOnlySpan<T>`를 받는 제네릭 메서드에 배열을 복사하지 않고 넘길 수 있습니다. 여기서는 `int[]`로부터 `T`를 추론합니다. 첫 요소를 읽는 메서드이므로 비어 있지 않은 데이터를 전달하세요. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

출력

```text
1
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

출력

```text
3
```

<a id="lambda-parameters"></a>

## 람다 매개 변수 한정자

델리게이트가 매개 변수 형식을 제공합니다. `out`은 계속 표시되어 람다가 값을 쓴다는 점을 알려 줍니다. 문맥에서 추론할 수 없다면 델리게이트 형식을 명시하세요. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

출력

```text
5
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

Measure readWidth = (text, out width) =>
{
    width = text.Length;
    return width > 0;
};
if (readWidth("oak", out int width))
    Console.WriteLine(width);

delegate bool Measure(string text, out int width);
```

출력

```text
3
```

<a id="field-backed-properties"></a>

## field를 사용하는 속성

setter에서 간단한 검사나 정규화를 적용할 때 `field`를 사용합니다. 저장 필드는 컴파일러가 만듭니다. 여러 값을 함께 검사한다면 명시적 필드가 더 읽기 쉬울 수 있습니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
var counter = new Counter { Count = -2 };
System.Console.WriteLine(counter.Count);

sealed class Counter
{
    public int Count
    {
        get;
        set => field = System.Math.Max(0, value);
    }
}
```

출력

```text
0
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

var download = new Download { Progress = 140 };
Console.WriteLine(download.Progress);

sealed class Download
{
    public int Progress
    {
        get;
        set => field = Math.Clamp(value, 0, 100);
    }
}
```

출력

```text
100
```

<a id="partial-members"></a>

## 부분 생성자와 이벤트

코드 생성 등으로 형식이 여러 부분으로 구성될 때 선언과 구현을 분리하세요. 이벤트 구현에는 `add`와 `remove`가 들어갑니다. 작은 형식에서는 일반 멤버가 대개 간단합니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
_ = new Signal();

sealed partial class Signal
{
    public partial Signal();
}

sealed partial class Signal
{
    public partial Signal() => System.Console.WriteLine(1);
}
```

출력

```text
1
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

var meter = new Meter(7);
meter.Changed += () => Console.WriteLine(meter.Step);
meter.Raise();

sealed partial class Meter
{
    public partial Meter(int step);
    public partial event Action Changed;
    public int Step { get; }
}

sealed partial class Meter
{
    private Action? listeners;

    public partial Meter(int step) => Step = step;

    public partial event Action Changed
    {
        add => listeners += value;
        remove => listeners -= value;
    }

    public void Raise() => listeners?.Invoke();
}
```

출력

```text
7
```

<a id="compound-operators"></a>

## 사용자 정의 복합 대입

인스턴스 `+=`는 의도적으로 상태를 바꾸는 누적 처리에 적합합니다. 동작의 영향이 분명하지 않다면 이름이 있는 메서드를 사용합니다. 연산자는 호출자가 예측할 수 있어야 합니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### 짧은 예제

```csharp
// PROJECT-EXAMPLE
var sum = new Total();
sum += 2;
System.Console.WriteLine(sum.Value);

sealed class Total
{
    public int Value { get; private set; }
    public void operator +=(int number) => Value += number;
}
```

출력

```text
2
```

### 실전 예제

```csharp
// PROJECT-EXAMPLE
using System;

var total = new WorkingTotal();
total += 8;
Console.WriteLine(total.Value);

sealed class WorkingTotal
{
    public int Value { get; private set; }
    public void operator +=(int value) => Value += value;
}
```

출력

```text
8
```

<a id="file-based"></a>

## 파일 기반 SDK 앱

작은 콘솔 도구에 사용할 수 있습니다. 블록을 `Example.cs`로 저장하고 `dotnet run --file Example.cs -- 12`를 실행하세요. `#:property`는 SDK 빌드 설정입니다. 게임 스크립트는 별도의 `.csx` 흐름으로 실행합니다. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### 짧은 예제

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

출력

```text
4
```

### 실전 예제

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

출력

```text
Cells: 12
```
