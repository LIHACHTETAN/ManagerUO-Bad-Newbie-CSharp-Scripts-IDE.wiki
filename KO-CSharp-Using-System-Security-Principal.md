[Українська](CSharp-Using-System-Security-Principal) · [Русский](RU-CSharp-Using-System-Security-Principal) · [English](EN-CSharp-Using-System-Security-Principal) · [Deutsch](DE-CSharp-Using-System-Security-Principal) · [Français](FR-CSharp-Using-System-Security-Principal) · [Italiano](IT-CSharp-Using-System-Security-Principal) · [Español](ES-CSharp-Using-System-Security-Principal) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Principal) · [日本語](JA-CSharp-Using-System-Security-Principal) · [한국어](KO-CSharp-Using-System-Security-Principal)

# `using System.Security.Principal;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

ID, 이름 및 역할 소속을 나타냅니다.

대표 형식 `GenericPrincipal`.

## 사용 시점

검증된 ID의 신뢰할 수 있는 역할로 권한을 확인하려면 `GenericPrincipal.IsInRole`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Principal;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Claims.dll`, `System.Security.Principal.Windows.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Principal;

System.Console.WriteLine(typeof(GenericPrincipal).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Principal;
using System;

var principal = new GenericPrincipal(new GenericIdentity("Example"), new[] { "Reader" });
Console.WriteLine(principal.IsInRole("Reader"));
```

## 관련 항목

- [Microsoft Learn · System.Security.Principal](https://learn.microsoft.com/dotnet/api/system.security.principal?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
