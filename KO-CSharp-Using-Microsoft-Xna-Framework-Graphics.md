[Українська](CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Русский](RU-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [English](EN-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Deutsch](DE-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Français](FR-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Italiano](IT-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [Español](ES-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [日本語](JA-CSharp-Using-Microsoft-Xna-Framework-Graphics) · [한국어](KO-CSharp-Using-Microsoft-Xna-Framework-Graphics)

# `using Microsoft.Xna.Framework.Graphics;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

그래픽 장치, 텍스처, 효과, 카메라 투영 및 그리기 API입니다.

대표 형식 `Viewport`.

## 사용 시점

오버레이의 뷰포트를 표시하고 가로세로 비율을 계산합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Xna.Framework.Graphics;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`, `FNA.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.Xna.Framework.Graphics;

System.Console.WriteLine(typeof(Viewport).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Xna.Framework.Graphics;

var viewport = new Viewport(0, 0, 1920, 1080);
Console.WriteLine(viewport.AspectRatio);
```

## 관련 항목

- [FNA](https://fna-xna.github.io/)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://fna-xna.github.io/`
