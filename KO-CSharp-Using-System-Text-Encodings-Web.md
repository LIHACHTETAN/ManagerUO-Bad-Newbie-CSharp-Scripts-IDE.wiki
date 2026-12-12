[Українська](CSharp-Using-System-Text-Encodings-Web) · [Русский](RU-CSharp-Using-System-Text-Encodings-Web) · [English](EN-CSharp-Using-System-Text-Encodings-Web) · [Deutsch](DE-CSharp-Using-System-Text-Encodings-Web) · [Français](FR-CSharp-Using-System-Text-Encodings-Web) · [Italiano](IT-CSharp-Using-System-Text-Encodings-Web) · [Español](ES-CSharp-Using-System-Text-Encodings-Web) · [繁體中文](ZH-TW-CSharp-Using-System-Text-Encodings-Web) · [日本語](JA-CSharp-Using-System-Text-Encodings-Web) · [한국어](KO-CSharp-Using-System-Text-Encodings-Web)

# `using System.Text.Encodings.Web;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

HTML, JavaScript 및 URL에 사용할 텍스트를 이스케이프합니다.

대표 형식 `HtmlEncoder`.

## 사용 시점

HTML에서 `<` 같은 문자가 텍스트로 표시되도록 일반 텍스트를 `HtmlEncoder`로 인코딩합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Text.Encodings.Web;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Text.Encodings.Web.dll`

## 짧은 예제 · .cs

```csharp
using System.Text.Encodings.Web;

System.Console.WriteLine(typeof(HtmlEncoder).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Text.Encodings.Web;
using System;

Console.WriteLine(HtmlEncoder.Default.Encode("<tag>"));
```

## 관련 항목

- [Microsoft Learn · System.Text.Encodings.Web](https://learn.microsoft.com/dotnet/api/system.text.encodings.web?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
