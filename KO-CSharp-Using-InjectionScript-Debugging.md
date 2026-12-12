[Українська](CSharp-Using-InjectionScript-Debugging) · [Русский](RU-CSharp-Using-InjectionScript-Debugging) · [English](EN-CSharp-Using-InjectionScript-Debugging) · [Deutsch](DE-CSharp-Using-InjectionScript-Debugging) · [Français](FR-CSharp-Using-InjectionScript-Debugging) · [Italiano](IT-CSharp-Using-InjectionScript-Debugging) · [Español](ES-CSharp-Using-InjectionScript-Debugging) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Debugging) · [日本語](JA-CSharp-Using-InjectionScript-Debugging) · [한국어](KO-CSharp-Using-InjectionScript-Debugging)

# `using InjectionScript.Debugging;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

디버거 스냅샷, 관찰한 호출 및 중단점을 나타냅니다.

대표 형식 `DebugVariableSnapshot`.

## 사용 시점

디버거에서 중단점에 캡처된 변수 값을 표시할 때 `DebugVariableSnapshot`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using InjectionScript.Debugging;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `InjectionScript.dll`

## 짧은 예제 · .cs

```csharp
using InjectionScript.Debugging;

System.Console.WriteLine(typeof(DebugVariableSnapshot).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using InjectionScript.Debugging;
using System;

Console.WriteLine(typeof(DebugVariableSnapshot).GetProperties().Length);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
