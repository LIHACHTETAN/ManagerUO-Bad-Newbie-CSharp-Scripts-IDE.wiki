[Українська](CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Русский](RU-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [English](EN-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Deutsch](DE-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Français](FR-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Italiano](IT-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [Español](ES-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [日本語](JA-CSharp-Using-System-Security-Authentication-ExtendedProtection) · [한국어](KO-CSharp-Using-System-Security-Authentication-ExtendedProtection)

# `using System.Security.Authentication.ExtendedProtection;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

채널 바인딩과 확장 인증 정책을 설명합니다.

대표 형식 `ExtendedProtectionPolicy`.

## 사용 시점

Windows 통합 인증에 채널 바인딩이 필요한지 확인하려면 `ExtendedProtectionPolicy`를 검토합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Authentication.ExtendedProtection;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.TypeConverter.dll`, `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Authentication.ExtendedProtection;

System.Console.WriteLine(typeof(ExtendedProtectionPolicy).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Authentication.ExtendedProtection;
using System;

var policy = new ExtendedProtectionPolicy(PolicyEnforcement.Never);
Console.WriteLine(policy.PolicyEnforcement);
```

## 관련 항목

- [Microsoft Learn · System.Security.Authentication.ExtendedProtection](https://learn.microsoft.com/dotnet/api/system.security.authentication.extendedprotection?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
