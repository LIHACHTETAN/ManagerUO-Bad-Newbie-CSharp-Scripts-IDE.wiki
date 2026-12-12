[Українська](CSharp-Using-MP3Sharp-IO) · [Русский](RU-CSharp-Using-MP3Sharp-IO) · [English](EN-CSharp-Using-MP3Sharp-IO) · [Deutsch](DE-CSharp-Using-MP3Sharp-IO) · [Français](FR-CSharp-Using-MP3Sharp-IO) · [Italiano](IT-CSharp-Using-MP3Sharp-IO) · [Español](ES-CSharp-Using-MP3Sharp-IO) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp-IO) · [日本語](JA-CSharp-Using-MP3Sharp-IO) · [한국어](KO-CSharp-Using-MP3Sharp-IO)

# `using MP3Sharp.IO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

RIFF/WAV 데이터와 버퍼링된 오디오 출력을 위한 도구를 제공합니다.

대표 형식 `WaveFile`.

## 사용 시점

디코더 테스트에서 PCM 출력을 RIFF/WAV로 저장해 들어보거나 비교할 때 `WaveFile`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp.IO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

## 짧은 예제 · .cs

```csharp
using MP3Sharp.IO;

System.Console.WriteLine(typeof(WaveFile).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp.IO;
using System;

Console.WriteLine(typeof(WaveFile).BaseType?.Name);
```

## 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
