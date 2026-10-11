[Українська](CSharp-Conversions) · [Русский](RU-CSharp-Conversions) · [English](EN-CSharp-Conversions) · [Deutsch](DE-CSharp-Conversions) · [Français](FR-CSharp-Conversions) · [Italiano](IT-CSharp-Conversions) · [Español](ES-CSharp-Conversions) · [繁體中文](ZH-TW-CSharp-Conversions) · [日本語](JA-CSharp-Conversions) · [한국어](KO-CSharp-Conversions)

# 값 변환 및 구문 분석

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

형식에서 허용하는 경우 캐스팅 없이 암시적 변환이 수행됩니다. 명시적인 내용은 `(Type)value`로 작성됩니다. 숫자를 캐스팅한다고 해서 문자열 구문 분석이 대체되는 것은 아닙니다. `TryParse`을 사용하면 예외 없이 텍스트를 확인할 수 있으며, `checked`는 정수 오버플로를 감지합니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int count))
    System.Console.WriteLine(count + 1);
```

결과:

```text
13
```

<!-- SIMPLE-CSharp-END -->

```csharp
int number = 42;
double wide = number;
int whole = (int)12.9;
if (int.TryParse("350", out int delay))
{
    await WaitAsync(delay);
}
UO.Print($"{wide}, {whole}");
```

유형 검사에는 `is`를 사용하고 참조 유형 변환에는 `as`를 사용합니다. 불일치가 있는 경우 결과는 `null`입니다. Boxing에서는 값 유형을 `object`로 설정하고, unboxing에는 적합한 소스 유형이 필요합니다.

```csharp
object value = "target";
if (value is string name)
{
    UO.Print(name.ToUpperInvariant());
}
long limit = checked((long)int.MaxValue + 1);
UO.Print(limit.ToString());
```

공식 문서: [값 변환 및 구문 분석 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/casting-and-type-conversions).

