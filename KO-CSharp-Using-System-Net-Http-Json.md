[Українська](CSharp-Using-System-Net-Http-Json) · [Русский](RU-CSharp-Using-System-Net-Http-Json) · [English](EN-CSharp-Using-System-Net-Http-Json) · [Deutsch](DE-CSharp-Using-System-Net-Http-Json) · [Français](FR-CSharp-Using-System-Net-Http-Json) · [Italiano](IT-CSharp-Using-System-Net-Http-Json) · [Español](ES-CSharp-Using-System-Net-Http-Json) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Http-Json) · [日本語](JA-CSharp-Using-System-Net-Http-Json) · [한국어](KO-CSharp-Using-System-Net-Http-Json)

# `using System.Net.Http.Json;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

HTTP 요청 본문을 직렬화하고 JSON 응답을 역직렬화합니다.

대표 형식 `JsonContent`.

## 사용 시점

형식이 지정된 데이터를 HTTP JSON 본문으로 바꾸고 전송 전에 확인하려면 `JsonContent.Create`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Http.Json;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Http.Json.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Http.Json;

System.Console.WriteLine(typeof(JsonContent).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Http.Json;
using System;

using var content = JsonContent.Create(new { Count = 3 });
Console.WriteLine(await content.ReadAsStringAsync());
```

## 관련 항목

- [Microsoft Learn · System.Net.Http.Json](https://learn.microsoft.com/dotnet/api/system.net.http.json?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
