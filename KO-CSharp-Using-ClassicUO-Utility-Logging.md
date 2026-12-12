[Українська](CSharp-Using-ClassicUO-Utility-Logging) · [Русский](RU-CSharp-Using-ClassicUO-Utility-Logging) · [English](EN-CSharp-Using-ClassicUO-Utility-Logging) · [Deutsch](DE-CSharp-Using-ClassicUO-Utility-Logging) · [Français](FR-CSharp-Using-ClassicUO-Utility-Logging) · [Italiano](IT-CSharp-Using-ClassicUO-Utility-Logging) · [Español](ES-CSharp-Using-ClassicUO-Utility-Logging) · [繁體中文](ZH-TW-CSharp-Using-ClassicUO-Utility-Logging) · [日本語](JA-CSharp-Using-ClassicUO-Utility-Logging) · [한국어](KO-CSharp-Using-ClassicUO-Utility-Logging)

# `using ClassicUO.Utility.Logging;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

클라이언트 로그와 메시지 수준 플래그입니다.

대표 형식 `LogTypes`.

## 사용 시점

기존 로거에 필요한 LogTypes 마스크를 지정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using ClassicUO.Utility.Logging;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `ClassicUO.Utility.dll`

## 짧은 예제 · .cs

```csharp
using ClassicUO.Utility.Logging;

System.Console.WriteLine(typeof(LogTypes).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using ClassicUO.Utility.Logging;

LogTypes severity = LogTypes.Warning | LogTypes.Error;
Console.WriteLine(severity.HasFlag(LogTypes.Error));
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
