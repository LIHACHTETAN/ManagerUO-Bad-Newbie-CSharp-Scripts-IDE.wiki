[Українська](CSharp-Using-InjectionScript-Runtime) · [Русский](RU-CSharp-Using-InjectionScript-Runtime) · [English](EN-CSharp-Using-InjectionScript-Runtime) · [Deutsch](DE-CSharp-Using-InjectionScript-Runtime) · [Français](FR-CSharp-Using-InjectionScript-Runtime) · [Italiano](IT-CSharp-Using-InjectionScript-Runtime) · [Español](ES-CSharp-Using-InjectionScript-Runtime) · [繁體中文](ZH-TW-CSharp-Using-InjectionScript-Runtime) · [日本語](JA-CSharp-Using-InjectionScript-Runtime) · [한국어](KO-CSharp-Using-InjectionScript-Runtime)

# `using InjectionScript.Runtime;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

게임 호출, 상태 및 이동을 위한 Injection 호환 계약을 담습니다.

대표 형식 `FollowComparison`.

## 사용 시점

`Follow` 중지 조건에서 높이나 거리를 임곗값과 비교할 때 `FollowComparison`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using InjectionScript.Runtime;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `InjectionScript.dll`

## 짧은 예제 · .cs

```csharp
using InjectionScript.Runtime;

System.Console.WriteLine(typeof(FollowComparison).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using InjectionScript.Runtime;
using System;

Console.WriteLine(typeof(FollowComparison).GetEnumNames().Length);
```

## 관련 항목

- [UO API](KO-Runtime-API-Alphabetical-Index)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
