[Українська](CSharp-Using-ClassicUO-Assets) · [Русский](RU-CSharp-Using-ClassicUO-Assets) · [English](EN-CSharp-Using-ClassicUO-Assets) · [Deutsch](DE-CSharp-Using-ClassicUO-Assets) · [Français](FR-CSharp-Using-ClassicUO-Assets) · [Italiano](IT-CSharp-Using-ClassicUO-Assets) · [Español](ES-CSharp-Using-ClassicUO-Assets) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Assets) · [日本語](JA-CSharp-Using-ClassicUO-Assets) · [한국어](KO-CSharp-Using-ClassicUO-Assets)

# `using ClassicUO.Assets;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

그래픽, 애니메이션, 지도, 팔레트, 타일 로더를 제공합니다.

대표 형식 `TileFlag`.

## 사용 시점

클라이언트 리소스를 분석할 때 TileFlag로 타일 속성을 확인합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Assets;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Assets.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Assets;

System.Console.WriteLine(typeof(TileFlag).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Assets;

var flags = TileFlag.Surface | TileFlag.Impassable;
Console.WriteLine((flags & TileFlag.Surface) != 0);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
