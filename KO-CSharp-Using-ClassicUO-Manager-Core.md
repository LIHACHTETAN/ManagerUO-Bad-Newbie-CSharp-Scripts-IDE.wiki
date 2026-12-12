[Українська](CSharp-Using-ClassicUO-Manager-Core) · [Русский](RU-CSharp-Using-ClassicUO-Manager-Core) · [English](EN-CSharp-Using-ClassicUO-Manager-Core) · [Deutsch](DE-CSharp-Using-ClassicUO-Manager-Core) · [Français](FR-CSharp-Using-ClassicUO-Manager-Core) · [Italiano](IT-CSharp-Using-ClassicUO-Manager-Core) · [Español](ES-CSharp-Using-ClassicUO-Manager-Core) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Manager-Core) · [日本語](JA-CSharp-Using-ClassicUO-Manager-Core) · [한국어](KO-CSharp-Using-ClassicUO-Manager-Core)

# `using ClassicUO.Manager.Core;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

프로필, 세션, Manager 진단용 모델과 서비스입니다.

대표 형식 `ManagerBuildInfo`.

## 사용 시점

통합 도구 보고서에서 Manager의 표시 버전을 읽습니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Manager.Core;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Manager.Core.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Manager.Core;

System.Console.WriteLine(typeof(ManagerBuildInfo).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Manager.Core;

Console.WriteLine(ManagerBuildInfo.DisplayVersion);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
