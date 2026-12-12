[Українська](CSharp-Using-ClassicUO-Game-Managers) · [Русский](RU-CSharp-Using-ClassicUO-Game-Managers) · [English](EN-CSharp-Using-ClassicUO-Game-Managers) · [Deutsch](DE-CSharp-Using-ClassicUO-Game-Managers) · [Français](FR-CSharp-Using-ClassicUO-Game-Managers) · [Italiano](IT-CSharp-Using-ClassicUO-Game-Managers) · [Español](ES-CSharp-Using-ClassicUO-Game-Managers) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Game-Managers) · [日本語](JA-CSharp-Using-ClassicUO-Game-Managers) · [한국어](KO-CSharp-Using-ClassicUO-Game-Managers)

# `using ClassicUO.Game.Managers;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

캐릭터 선택 이력을 관리하는 클라이언트 형식입니다.

대표 형식 `LastCharacterInfo`.

## 사용 시점

테스트 데이터에 마지막으로 선택한 캐릭터 항목을 만듭니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Game.Managers;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `cuo.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Game.Managers;

System.Console.WriteLine(typeof(LastCharacterInfo).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Game.Managers;

var entry = new LastCharacterInfo { LastCharacterName = "Test Mage" };
Console.WriteLine(entry.LastCharacterName);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
