[Українська](CSharp-Members) · [Русский](RU-CSharp-Members) · [English](EN-CSharp-Members) · [Deutsch](DE-CSharp-Members) · [Français](FR-CSharp-Members) · [Italiano](IT-CSharp-Members) · [Español](ES-CSharp-Members) · [繁體中文](ZH-TW-CSharp-Members) · [日本語](JA-CSharp-Members) · [한국어](KO-CSharp-Members)

# 필드, 속성, 인덱서 및 수정자

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

`public`, `private`, `protected`, `internal`, `protected internal` 및 `private protected`는 가용성을 지정합니다. `static`는 유형을 나타내고, `readonly`은 필드 항목을 제한하고, `const`은 상수를 지정합니다. 이 숙소는 `get`, `set` 또는 `init`을 사용합니다. 인덱서는 `[]`를 통해 액세스를 제공합니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = 7;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set; } }
```

결과:

```text
7
```

<!-- SIMPLE-CSharp-END -->

```csharp
sealed class Config
{
    private int delay = 100;
    public string Name { get; init; } = "default";
    public int Delay
    {
        get => delay;
        set => delay = Math.Clamp(value, 0, 5000);
    }
}

var config = new Config { Name = "Gather", Delay = 150 };
await WaitAsync(config.Delay);
UO.Print(config.Name);
```

```csharp
sealed class Counters
{
    private readonly Dictionary<string, int> values = new();
    public int this[string name]
    {
        get => values.TryGetValue(name, out int value) ? value : 0;
        set => values[name] = value;
    }
}

var counters = new Counters();
counters["items"] = 3;
UO.Print(counters["items"].ToString());
```

`required`에서는 객체가 생성될 때 멤버를 채워야 합니다. 개체 및 컬렉션 초기화 프로그램은 유효한 게임 값 확인을 대체하지 않습니다. 부분 유형 `partial`은 단일 프로젝트를 컴파일할 때 여러 선언을 결합합니다.

공식 문서: [필드, 속성, 인덱서 및 수정자 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties).

