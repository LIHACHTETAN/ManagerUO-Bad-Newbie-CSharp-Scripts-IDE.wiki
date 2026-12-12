[Українська](CSharp-Using-System-Net-Http-Headers) · [Русский](RU-CSharp-Using-System-Net-Http-Headers) · [English](EN-CSharp-Using-System-Net-Http-Headers) · [Deutsch](DE-CSharp-Using-System-Net-Http-Headers) · [Français](FR-CSharp-Using-System-Net-Http-Headers) · [Italiano](IT-CSharp-Using-System-Net-Http-Headers) · [Español](ES-CSharp-Using-System-Net-Http-Headers) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Headers) · [日本語](JA-CSharp-Using-System-Net-Http-Headers) · [한국어](KO-CSharp-Using-System-Net-Http-Headers)

# `using System.Net.Http.Headers;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

형식이 지정된 HTTP 헤더를 구문 분석하고 서식을 지정합니다.

대표 형식 `MediaTypeHeaderValue`.

## 사용 시점

수신한 `Content-Type` 헤더에서 미디어 형식과 문자 인코딩을 따로 읽으려면 `MediaTypeHeaderValue`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Http.Headers;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Http.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Http.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Http.Headers;

System.Console.WriteLine(typeof(MediaTypeHeaderValue).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Http.Headers;
using System;

var type = MediaTypeHeaderValue.Parse("application/json; charset=utf-8");
Console.WriteLine(type.CharSet);
```

## 관련 항목

- [Microsoft Learn · System.Net.Http.Headers](https://learn.microsoft.com/dotnet/api/system.net.http.headers?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
