[Українська](CSharp-Using-System-Security-Policy) · [Русский](RU-CSharp-Using-System-Security-Policy) · [English](EN-CSharp-Using-System-Security-Policy) · [Deutsch](DE-CSharp-Using-System-Security-Policy) · [Français](FR-CSharp-Using-System-Security-Policy) · [Italiano](IT-CSharp-Using-System-Security-Policy) · [Español](ES-CSharp-Using-System-Security-Policy) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Policy) · [日本語](JA-CSharp-Using-System-Security-Policy) · [한국어](KO-CSharp-Using-System-Security-Policy)

# `using System.Security.Policy;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

.NET Framework 신뢰 정책에 쓰이던 증거 개체를 담습니다.

대표 형식 `Evidence`.

## 사용 시점

어셈블리 출처에 따라 판단하던 기존 코드 액세스 보안 정책을 감사할 때 `Evidence`를 검토합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Policy;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Security.AccessControl.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.AccessControl.dll`, `System.Security.Permissions.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Policy;

System.Console.WriteLine(typeof(Evidence).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Policy;
using System;

Console.WriteLine(typeof(Evidence).Name);
```

## 관련 항목

- [Microsoft Learn · System.Security.Policy](https://learn.microsoft.com/dotnet/api/system.security.policy?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
