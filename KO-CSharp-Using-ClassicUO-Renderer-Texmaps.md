[Українська](CSharp-Using-ClassicUO-Renderer-Texmaps) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Texmaps) · [English](EN-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Texmaps) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Texmaps) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Texmaps) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Texmaps) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Texmaps)

# `using ClassicUO.Renderer.Texmaps;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

지형 렌더링에 사용하는 표면 텍스처입니다.

대표 형식 `Texmap`.

## 사용 시점

그리기 전에 초기화된 아틀라스에서 지형 타일을 제공하는지 확인합니다。

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Texmaps;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Texmaps;

System.Console.WriteLine(typeof(Texmap).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Texmaps;

static bool HasTerrain(Texmap? atlas, uint id) =>
    atlas is not null && atlas.GetTexmap(id).Texture is not null;

Console.WriteLine(HasTerrain(null, 42));
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
