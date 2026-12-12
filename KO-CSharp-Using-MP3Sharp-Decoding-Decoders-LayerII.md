[Українська](CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Русский](RU-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [English](EN-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Deutsch](DE-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Français](FR-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Italiano](IT-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [Español](ES-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [日本語](JA-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII) · [한국어](KO-CSharp-Using-MP3Sharp-Decoding-Decoders-LayerII)

# `using MP3Sharp.Decoding.Decoders.LayerII;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

MPEG Layer II 부대역 디코딩 구현을 담습니다.

대표 형식 `SubbandLayer2`.

## 사용 시점

비트 할당과 서브밴드 디코딩을 디버그할 때 MPEG Layer II 테스트 자료로 `SubbandLayer2`를 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.Decoding.Decoders.LayerII;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

## 짧은 예제 · .cs

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;

System.Console.WriteLine(typeof(SubbandLayer2).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.Decoding.Decoders.LayerII;
using System;

Console.WriteLine(typeof(SubbandLayer2).GetConstructors().Length);
```

## 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
