[Українська](CSharp-Using-System-Net-Sockets) · [Русский](RU-CSharp-Using-System-Net-Sockets) · [English](EN-CSharp-Using-System-Net-Sockets) · [Deutsch](DE-CSharp-Using-System-Net-Sockets) · [Français](FR-CSharp-Using-System-Net-Sockets) · [Italiano](IT-CSharp-Using-System-Net-Sockets) · [Español](ES-CSharp-Using-System-Net-Sockets) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Sockets) · [日本語](JA-CSharp-Using-System-Net-Sockets) · [한국어](KO-CSharp-Using-System-Net-Sockets)

# `using System.Net.Sockets;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

전송 엔드포인트와 저수준 소켓 클라이언트 또는 서버를 나타냅니다.

대표 형식 `Socket`.

## 사용 시점

주소 패밀리, 스트림 종류 및 TCP 입출력을 명시적으로 제어하는 프로토콜에는 `Socket`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Sockets;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Primitives.dll`, `System.Net.Sockets.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Primitives.dll`, `System.Net.Sockets.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Sockets;

System.Console.WriteLine(typeof(Socket).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Sockets;
using System;

using var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
Console.WriteLine(socket.SocketType);
```

## 관련 항목

- [Microsoft Learn · System.Net.Sockets](https://learn.microsoft.com/dotnet/api/system.net.sockets?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
