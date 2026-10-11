[Українська](CSharp-Nullability) · [Русский](RU-CSharp-Nullability) · [English](EN-CSharp-Nullability) · [Deutsch](DE-CSharp-Nullability) · [Français](FR-CSharp-Nullability) · [Italiano](IT-CSharp-Nullability) · [Español](ES-CSharp-Nullability) · [繁體中文](ZH-TW-CSharp-Nullability) · [日本語](JA-CSharp-Nullability) · [한국어](KO-CSharp-Nullability)

# null, null 허용 유형 및 검사

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

`T?` 값 유형에는 값이 허용되지 않습니다(예: `int?`). 참조 유형에 대한 Null 허용 주석은 컴파일러가 `null`에 대한 잠재적인 참조를 찾는 데 도움이 됩니다. 자동 런타임 검사를 추가하지 않습니다. `?.`는 조건부 액세스를 수행하고, `??`는 대체를 지정하고, `??=`는 `null`에 할당합니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

결과:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

```csharp
string? name = null;
string display = name ?? "unknown";
int length = name?.Length ?? 0;
UO.Print($"{display}: {length}");
```

```csharp
int? amount = null;
amount ??= 1;
if (amount is int value)
{
    UO.Print(value.ToString());
}
```

`!` 연산자는 null 구문 분석 경고를 억제하지만 예외를 방지하지는 않습니다. null 허용 값 유형의 경우 `HasValue`를 확인하거나 와일드카드를 사용하거나 `GetValueOrDefault`를 사용하세요. 누락된 개체와 숫자 0은 서로 다른 상태입니다.

공식 문서: [null, null 허용 유형 및 검사 - Microsoft 알아보기](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references).

