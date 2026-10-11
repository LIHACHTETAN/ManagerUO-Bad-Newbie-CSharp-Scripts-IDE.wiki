[Українська](CSharp-Syntax) · [Русский](RU-CSharp-Syntax) · [English](EN-CSharp-Syntax) · [Deutsch](DE-CSharp-Syntax) · [Français](FR-CSharp-Syntax) · [Italiano](IT-CSharp-Syntax) · [Español](ES-CSharp-Syntax) · [繁體中文](ZH-TW-CSharp-Syntax) · [日本語](JA-CSharp-Syntax) · [한국어](KO-CSharp-Syntax)

# 구문, 설명 및 이름

[설명서 C#](KO-CSharp-Language-Manual) · [예시 UO](KO-Runtime-API-Alphabetical-Index)

이름은 대소문자를 구분합니다. `value`와 `Value`는 서로 다른 식별자입니다. 키워드는 `@`와 함께 이름으로 사용될 수 있습니다(예: `@event`). 공백은 일반적으로 토큰을 구분하며 `{ }`는 블록을 정의합니다. 댓글 `//`는 줄 끝까지 계속되고, `/* */`는 여러 줄에 걸쳐 있습니다.




<!-- SIMPLE-CSharp-START -->
### 간단한 예제 (Example.cs)

이 예제를 `Example.cs`로 따로 저장하고 이 페이지의 다른 예제와 독립적으로 실행하세요.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
// A statement ends with a semicolon.
int count = 3;
System.Console.WriteLine(count);
```

결과:

```text
3
```

<!-- SIMPLE-CSharp-END -->

```csharp
// A short local report.
int @event = 1;
/* This block does not execute. */
UO.Print($"Event number: {@event}");
```

리터럴은 숫자, 문자열, 문자, `true`, `false` 및 `null`를 지정합니다. 문자열과 이름에는 유니코드가 허용됩니다. `'A'` 문자와 `"A"` 문자열을 혼동하지 마세요.

```csharp
int graphic = 0x0EED;
int mask = 0b0011;
long large = 1_000_000L;
char letter = 'A';
bool ready = true;
UO.Print($"{graphic}, {mask}, {large}, {letter}, {ready}");
```

공식 문서: [구문, 설명 및 이름 - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/tokens/).

