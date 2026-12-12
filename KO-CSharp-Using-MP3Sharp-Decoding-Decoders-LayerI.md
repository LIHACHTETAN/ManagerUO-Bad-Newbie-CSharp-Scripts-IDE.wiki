[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerI)

# `using MP3Sharp.Decoding.Decoders.LayerI;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

MPEG Layer I 부대역 디코딩 구현을 담습니다.

대표 형식 `SubbandLayer1`.

## 사용 시점

서브밴드 처리에 문제가 있을 때 MPEG Layer I 테스트 자료로 `SubbandLayer1`을 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders.LayerI;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

## 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;

System.Console.WriteLine(typeof(SubbandLayer1).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders.LayerI;
using System;

Console.WriteLine(typeof(SubbandLayer1).GetConstructors().Length);
```

## 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
