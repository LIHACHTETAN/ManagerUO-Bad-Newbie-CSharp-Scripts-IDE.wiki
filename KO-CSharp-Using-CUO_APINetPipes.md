[Українська](CSharp-Using-CUO_APINetPipes) · [Русский](RU-CSharp-Using-CUO_APINetPipes) · [English](EN-CSharp-Using-CUO_APINetPipes) · [Deutsch](DE-CSharp-Using-CUO_APINetPipes) · [Français](FR-CSharp-Using-CUO_APINetPipes) · [Italiano](IT-CSharp-Using-CUO_APINetPipes) · [Español](ES-CSharp-Using-CUO_APINetPipes) · [繁體中文](ZH-TW-CSharp-Using-CUO_APINetPipes) · [日本語](JA-CSharp-Using-CUO_APINetPipes) · [한국어](KO-CSharp-Using-CUO_APINetPipes)

# `using CUO_APINetPipes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

클라이언트 어댑터 내부 파이프 프로토콜의 구성 요소를 담습니다.

대표 형식 `PacketTypes`.

## 사용 시점

어댑터 내부 채널의 양쪽을 유지보수할 때 `PacketTypes`로 메시지 형식이 일치하는지 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using CUO_APINetPipes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuoapi.dll`

## 짧은 예제 · .cs

```csharp
using CUO_APINetPipes;

System.Console.WriteLine(typeof(PacketTypes).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using CUO_APINetPipes;
using System;

Console.WriteLine(typeof(PacketTypes).IsEnum);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
