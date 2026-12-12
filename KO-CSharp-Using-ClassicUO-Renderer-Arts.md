[Українська](CSharp-Using-ClassicUO-Renderer-Arts) · [Русский](RU-CSharp-Using-ClassicUO-Renderer-Arts) · [English](EN-CSharp-Using-ClassicUO-Renderer-Arts) · [Deutsch](DE-CSharp-Using-ClassicUO-Renderer-Arts) · [Français](FR-CSharp-Using-ClassicUO-Renderer-Arts) · [Italiano](IT-CSharp-Using-ClassicUO-Renderer-Arts) · [Español](ES-CSharp-Using-ClassicUO-Renderer-Arts) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Renderer-Arts) · [日本語](JA-CSharp-Using-ClassicUO-Renderer-Arts) · [한국어](KO-CSharp-Using-ClassicUO-Renderer-Arts)

# `using ClassicUO.Renderer.Arts;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

렌더러의 지형 및 오브젝트 그래픽입니다.

대표 형식 `Art`.

## 사용 시점

초기화된 아틀라스에서 오브젝트 스프라이트를 조회합니다. 오프라인 예제는 null을 전달합니다。

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Renderer.Arts;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Renderer.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Renderer.Arts;

System.Console.WriteLine(typeof(Art).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Renderer.Arts;

static bool HasArt(Art? atlas, uint id) =>
    atlas is not null && atlas.GetArt(id).Texture is not null;

Console.WriteLine(HasArt(null, 42));
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
