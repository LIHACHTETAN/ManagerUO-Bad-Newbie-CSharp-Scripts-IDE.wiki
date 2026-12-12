[Українська](CSharp-Using-System-Net-Quic) · [Русский](RU-CSharp-Using-System-Net-Quic) · [English](EN-CSharp-Using-System-Net-Quic) · [Deutsch](DE-CSharp-Using-System-Net-Quic) · [Français](FR-CSharp-Using-System-Net-Quic) · [Italiano](IT-CSharp-Using-System-Net-Quic) · [Español](ES-CSharp-Using-System-Net-Quic) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Quic) · [日本語](JA-CSharp-Using-System-Net-Quic) · [한국어](KO-CSharp-Using-System-Net-Quic)

# `using System.Net.Quic;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

QUIC 연결과 다중화된 스트림을 나타냅니다.

대표 형식 `QuicConnection`.

## 사용 시점

QUIC를 선택하기 전에 `QuicConnection.IsSupported`를 확인하고 현재 플랫폼이 지원하지 않으면 다른 전송 수단을 제공합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Quic;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Quic.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Quic;

System.Console.WriteLine(typeof(QuicConnection).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Quic;
using System;

Console.WriteLine(QuicConnection.IsSupported);
```

## 관련 항목

- [Microsoft Learn · System.Net.Quic](https://learn.microsoft.com/dotnet/api/system.net.quic?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
