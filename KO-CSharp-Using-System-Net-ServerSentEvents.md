[Українська](CSharp-Using-System-Net-ServerSentEvents) · [Русский](RU-CSharp-Using-System-Net-ServerSentEvents) · [English](EN-CSharp-Using-System-Net-ServerSentEvents) · [Deutsch](DE-CSharp-Using-System-Net-ServerSentEvents) · [Français](FR-CSharp-Using-System-Net-ServerSentEvents) · [Italiano](IT-CSharp-Using-System-Net-ServerSentEvents) · [Español](ES-CSharp-Using-System-Net-ServerSentEvents) · [繁體中文](ZH-TW-CSharp-Using-System-Net-ServerSentEvents) · [日本語](JA-CSharp-Using-System-Net-ServerSentEvents) · [한국어](KO-CSharp-Using-System-Net-ServerSentEvents)

# `using System.Net.ServerSentEvents;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Server-Sent Events 스트림을 구문 분석하고 서식을 지정합니다.

대표 형식 `SseParser`.

## 사용 시점

서버가 오래 유지되는 `text/event-stream`으로 응답할 때 `SseParser`로 완전한 이벤트를 하나씩 읽습니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.ServerSentEvents;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.ServerSentEvents.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.ServerSentEvents;

System.Console.WriteLine(typeof(SseParser).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.ServerSentEvents;
using System;

using var stream = new System.IO.MemoryStream("data: ready\n\n"u8.ToArray());
foreach (var item in SseParser.Create(stream).Enumerate())
    Console.WriteLine(item.Data);
```

## 관련 항목

- [Microsoft Learn · System.Net.ServerSentEvents](https://learn.microsoft.com/dotnet/api/system.net.serversentevents?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
