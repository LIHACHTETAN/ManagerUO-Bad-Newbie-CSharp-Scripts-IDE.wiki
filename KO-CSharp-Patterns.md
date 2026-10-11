[Українська](CSharp-Patterns) · [Русский](RU-CSharp-Patterns) · [English](EN-CSharp-Patterns) · [Deutsch](DE-CSharp-Patterns) · [Français](FR-CSharp-Patterns) · [Italiano](IT-CSharp-Patterns) · [Español](ES-CSharp-Patterns) · [繁體中文](ZH-TW-CSharp-Patterns) · [日本語](JA-CSharp-Patterns) · [한국어](KO-CSharp-Patterns)

# 패턴 매칭

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

템플릿은 동시에 값을 확인하고 데이터를 검색할 수 있습니다. 상수, 유형, 속성, 위치, 관계, 목록 및 논리 조합 `and`, `or`, `not`에 대한 템플릿을 사용할 수 있습니다. `_`는 폐기된 값을 나타냅니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

결과:

```text
True
```

<!-- SIMPLE-CSharp-END -->

```csharp
object value = "backpack";
if (value is string { Length: > 0 } name)
{
    UO.Print(name);
}
```

```csharp
int[] numbers = [1, 2, 3];
string shape = numbers switch
{
    [1, .., 3] => "starts with 1 and ends with 3",
    [] => "empty",
    _ => "other"
};
UO.Print(shape);
```

공식 문서: [패턴 일치 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns).

