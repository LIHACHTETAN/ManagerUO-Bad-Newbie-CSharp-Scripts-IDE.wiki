[Українська](CSharp-Using-System-Net-Http) · [Русский](RU-CSharp-Using-System-Net-Http) · [English](EN-CSharp-Using-System-Net-Http) · [Deutsch](DE-CSharp-Using-System-Net-Http) · [Français](FR-CSharp-Using-System-Net-Http) · [Italiano](IT-CSharp-Using-System-Net-Http) · [Español](ES-CSharp-Using-System-Net-Http) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http) · [日本語](JA-CSharp-Using-System-Net-Http) · [한국어](KO-CSharp-Using-System-Net-Http)

# `using System.Net.Http;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

HTTP 요청을 구성하고 취소와 스트리밍을 지원하는 방식으로 응답을 읽습니다.

대표 형식 `HttpClient`.

## 사용 시점

재사용하는 `HttpClient`로 보내기 전에 `HttpRequestMessage`로 메서드, URL 또는 헤더를 설정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Http;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Http.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Http.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Http;

System.Console.WriteLine(typeof(HttpClient).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Http;
using System;

using var request = new HttpRequestMessage(HttpMethod.Get, "https://example.invalid/status");
Console.WriteLine(request.Method);
```

## 관련 항목

- [Microsoft Learn · System.Net.Http](https://learn.microsoft.com/dotnet/api/system.net.http?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
