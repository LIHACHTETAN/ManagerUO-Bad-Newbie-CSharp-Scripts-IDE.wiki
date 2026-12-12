[Українська](CSharp-Using-MP3Sharp) · [Русский](RU-CSharp-Using-MP3Sharp) · [English](EN-CSharp-Using-MP3Sharp) · [Deutsch](DE-CSharp-Using-MP3Sharp) · [Français](FR-CSharp-Using-MP3Sharp) · [Italiano](IT-CSharp-Using-MP3Sharp) · [Español](ES-CSharp-Using-MP3Sharp) · [繁體中文](ZH-TW-CSharp-Using-MP3Sharp) · [日本語](JA-CSharp-Using-MP3Sharp) · [한국어](KO-CSharp-Using-MP3Sharp)

# `using MP3Sharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

MP3 프레임을 PCM 데이터로 디코딩하는 스트림을 제공합니다.

대표 형식 `MP3Stream`.

## 사용 시점

오디오 구성 요소가 압축된 MP3 프레임을 PCM으로 변환해 `Stream`으로 읽을 때 `MP3Stream`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using MP3Sharp;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `MP3Sharp.dll`

## 짧은 예제 · .cs

```csharp
using MP3Sharp;

System.Console.WriteLine(typeof(MP3Stream).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using MP3Sharp;
using System;

Console.WriteLine(typeof(System.IO.Stream).IsAssignableFrom(typeof(MP3Stream)));
```

## 관련 항목

- [MP3Sharp](https://github.com/ZaneDubya/MP3Sharp)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
