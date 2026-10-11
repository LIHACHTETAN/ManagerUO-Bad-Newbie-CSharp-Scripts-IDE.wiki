[Українська](CSharp-Delegates-Lambdas) · [Русский](RU-CSharp-Delegates-Lambdas) · [English](EN-CSharp-Delegates-Lambdas) · [Deutsch](DE-CSharp-Delegates-Lambdas) · [Français](FR-CSharp-Delegates-Lambdas) · [Italiano](IT-CSharp-Delegates-Lambdas) · [Español](ES-CSharp-Delegates-Lambdas) · [繁體中文](ZH-TW-CSharp-Delegates-Lambdas) · [日本語](JA-CSharp-Delegates-Lambdas) · [한국어](KO-CSharp-Delegates-Lambdas)

# 대리자, 람다 및 클로저

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

대리자는 특정 서명의 호출된 함수를 저장합니다. `Action`는 결과를 반환하지 않고, `Func`는 결과를 반환하고, `Predicate<T>`는 `bool`를 반환합니다. Lambda는 `arguments => expression` 또는 블록으로 작성됩니다. 캡처된 변수는 클로저에 속하므로 해당 값을 변경하면 후속 호출에 영향을 줍니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

결과:

```text
8
```

<!-- SIMPLE-CSharp-END -->

```csharp
Func<int, int, int> add = (left, right) => left + right;
Action<string> report = text => UO.Print(text);
report($"Total={add(2, 3)}");
```

```csharp
int count = 0;
Action next = () => count++;
next();
next();
UO.Print($"Count={count}");
```

메서드의 시그니처가 대리자와 일치하면 메서드를 메서드 그룹으로 전달할 수 있습니다. `static`-lambda는 로컬 컨텍스트를 캡처하지 않습니다. 작업 반환 람다의 경우 `Func<Task>` 또는 `Func<T,Task>`를 사용하고 작업을 기다립니다. `async void`는 `void`를 요구하는 이벤트 핸들러에게 맡겨집니다.

공식 문서: [대리자, 람다 및 클로저 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).

