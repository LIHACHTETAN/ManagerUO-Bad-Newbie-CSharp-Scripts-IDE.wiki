[Українська](CSharp-Using-System-Net-WebSockets) · [Русский](RU-CSharp-Using-System-Net-WebSockets) · [English](EN-CSharp-Using-System-Net-WebSockets) · [Deutsch](DE-CSharp-Using-System-Net-WebSockets) · [Français](FR-CSharp-Using-System-Net-WebSockets) · [Italiano](IT-CSharp-Using-System-Net-WebSockets) · [Español](ES-CSharp-Using-System-Net-WebSockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-WebSockets) · [日本語](JA-CSharp-Using-System-Net-WebSockets) · [한국어](KO-CSharp-Using-System-Net-WebSockets)

# `using System.Net.WebSockets;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

WebSocket 세션, 프레임 및 종료 상태를 정의합니다.

대표 형식 `ClientWebSocket`.

## 사용 시점

실시간 업데이트 클라이언트에서 `ClientWebSocket.State`를 확인하여 양방향 연결을 읽을지 닫을지 결정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.WebSockets;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.HttpListener.dll`, `System.Net.WebSockets.Client.dll`, `System.Net.WebSockets.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.WebSockets;

System.Console.WriteLine(typeof(ClientWebSocket).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.WebSockets;
using System;

using var socket = new ClientWebSocket();
Console.WriteLine(socket.State);
```

## 관련 항목

- [Microsoft Learn · System.Net.WebSockets](https://learn.microsoft.com/dotnet/api/system.net.websockets?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
