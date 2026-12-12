[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders)

# `using MP3Sharp.Decoding.Decoders;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

디코더 인터페이스와 각 MPEG 계층용 구현을 정의합니다.

대표 형식 `IFrameDecoder`.

## 사용 시점

특정 MPEG 레이어를 처리하는 디코더를 식별할 때 `IFrameDecoder` 구현을 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

## 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders;

System.Console.WriteLine(typeof(IFrameDecoder).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders;
using System;

Console.WriteLine(typeof(IFrameDecoder).IsAssignableFrom(typeof(LayerIDecoder)));
```

## 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
