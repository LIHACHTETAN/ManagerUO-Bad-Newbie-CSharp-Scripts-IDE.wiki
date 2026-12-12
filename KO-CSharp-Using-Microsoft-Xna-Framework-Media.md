[Українська](CSharp-Using-Microsoft-Xna-Framework-Media) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Media) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Media) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Media) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Media) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Media) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Media) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Media) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Media) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Media)

# `using Microsoft.Xna.Framework.Media;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

미디어 재생과 음악 또는 영상의 상태 형식입니다.

대표 형식 `MediaState`.

## 사용 시점

재생 상태에 따라 표시기를 갱신합니다. 예제는 일시 정지 상태를 나타냅니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Media;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `FNA.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Media;

System.Console.WriteLine(typeof(MediaState).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Media;

MediaState state = MediaState.Paused;
Console.WriteLine(state == MediaState.Playing ? "Playing" : "Idle");
```

## 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
