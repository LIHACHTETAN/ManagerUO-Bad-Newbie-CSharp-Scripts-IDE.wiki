[Українська](CSharp-Using-ClassicUO-Utility-Platforms) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Platforms) · [English](EN-CSharp-Using-ClassicUO-Utility-Platforms) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Platforms) · [Français](FR-CSharp-Using-ClassicUO-Utility-Platforms) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Platforms) · [Español](ES-CSharp-Using-ClassicUO-Utility-Platforms) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Platforms) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Platforms) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Platforms)

# `using ClassicUO.Utility.Platforms;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

클라이언트의 플랫폼 감지와 운영체제 통합 기능입니다.

대표 형식 `PlatformHelper`.

## 사용 시점

PlatformHelper로 운영체제별 기능을 선택합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Utility.Platforms;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Utility.Platforms;

System.Console.WriteLine(typeof(PlatformHelper).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Utility.Platforms;

Console.WriteLine(PlatformHelper.IsWindows ? "Windows" : "Other platform");
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
