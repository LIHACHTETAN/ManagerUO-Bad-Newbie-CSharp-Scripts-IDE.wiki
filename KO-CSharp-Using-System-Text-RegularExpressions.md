[Українська](CSharp-Using-System-Text-RegularExpressions) · [Русский](RU-CSharp-Using-System-Text-RegularExpressions) · [English](EN-CSharp-Using-System-Text-RegularExpressions) · [Deutsch](DE-CSharp-Using-System-Text-RegularExpressions) · [Français](FR-CSharp-Using-System-Text-RegularExpressions) · [Italiano](IT-CSharp-Using-System-Text-RegularExpressions) · [Español](ES-CSharp-Using-System-Text-RegularExpressions) · [繁體中文](ZH-TW-CSharp-Using-System-Text-RegularExpressions) · [日本語](JA-CSharp-Using-System-Text-RegularExpressions) · [한국어](KO-CSharp-Using-System-Text-RegularExpressions)

# `using System.Text.RegularExpressions;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

패턴을 사용해 텍스트를 검색, 검증 및 바꿉니다.

대표 형식 `Regex`.

## 사용 시점

카운터 줄의 숫자처럼 알려진 텍스트 형식의 일치 구간을 추출하려면 `Regex.Match`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Text.RegularExpressions;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Text.RegularExpressions.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Text.RegularExpressions.dll`

## 짧은 예제 · .cs

```csharp
using System.Text.RegularExpressions;

System.Console.WriteLine(typeof(Regex).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Text.RegularExpressions;
using System;

var match = Regex.Match("ore: 42", @"\d+");
Console.WriteLine(match.Value);
```

## 관련 항목

- [Microsoft Learn · System.Text.RegularExpressions](https://learn.microsoft.com/dotnet/api/system.text.regularexpressions?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
