[Українська](CSharp-Using-ClassicUO-Network-Socket) · [Русский](RU-CSharp-Using-ClassicUO-Network-Socket) · [English](EN-CSharp-Using-ClassicUO-Network-Socket) · [Deutsch](DE-CSharp-Using-ClassicUO-Network-Socket) · [Français](FR-CSharp-Using-ClassicUO-Network-Socket) · [Italiano](IT-CSharp-Using-ClassicUO-Network-Socket) · [Español](ES-CSharp-Using-ClassicUO-Network-Socket) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Network-Socket) · [日本語](JA-CSharp-Using-ClassicUO-Network-Socket) · [한국어](KO-CSharp-Using-ClassicUO-Network-Socket)

# `using ClassicUO.Network.Socket;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

클라이언트 소켓 계층의 전송 형식입니다.

대표 형식 `SocketWrapperType`.

## 사용 시점

진단 보고서에 전송 형식 이름을 표시합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Network.Socket;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Network.Socket;

System.Console.WriteLine(typeof(SocketWrapperType).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Network.Socket;

Console.WriteLine(string.Join(", ", Enum.GetNames<SocketWrapperType>()));
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
