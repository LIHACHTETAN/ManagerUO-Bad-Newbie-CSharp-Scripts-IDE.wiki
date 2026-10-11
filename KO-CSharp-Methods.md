[Українська](CSharp-Methods) · [Русский](RU-CSharp-Methods) · [English](EN-CSharp-Methods) · [Deutsch](DE-CSharp-Methods) · [Français](FR-CSharp-Methods) · [Italiano](IT-CSharp-Methods) · [Español](ES-CSharp-Methods) · [繁體中文](ZH-TW-CSharp-Methods) · [日本語](JA-CSharp-Methods) · [한국어](KO-CSharp-Methods)

# 메소드, 매개변수 및 로컬 함수

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

이 메소드는 결과 유형, 이름 및 매개변수를 선언합니다. `void`는 결과가 없음을 의미합니다. 다른 방법은 `return`을 통해 값을 반환합니다. 과부하는 매개변수가 다릅니다. 명명된 매개변수와 선택적 매개변수는 특정 메소드 선언을 참조합니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) => value * 2;
System.Console.WriteLine(Double(4));
```

결과:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
string MakeMessage(string name, int count = 1)
{
    return $"{name}: {count}";
}
UO.Print(MakeMessage(name: "Items", count: 3));
UO.Print(MakeMessage("Attempt"));
```

```csharp
int Total(params int[] numbers) => numbers.Sum();
int value = Total(2, 3, 4);
UO.Print(value.ToString());
```

일반 매개변수는 변수 값을 전달합니다. 객체에 대한 참조의 경우 참조 자체가 복사됩니다. `ref`를 사용하면 호출 코드의 변수를 읽고 변경할 수 있고, `out`에서는 출력 값을 할당해야 하며, `in`는 읽기 전용 링크를 통해 인수를 전달합니다. 결과를 반환하는 것, 메서드를 호출하는 것, 선언하는 것은 서로 다른 작업입니다.

```csharp
void Increment(ref int number) => number++;
int current = 1;
Increment(ref current);
bool parsed = int.TryParse("42", out int result);
UO.Print($"Current={current}, parsed={parsed}, result={result}");
```

공식 문서: [메서드, 매개변수 및 로컬 함수 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods).

