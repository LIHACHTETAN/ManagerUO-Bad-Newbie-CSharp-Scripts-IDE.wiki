[Українська](CSharp-Using-System-Security-Authentication) · [Русский](RU-CSharp-Using-System-Security-Authentication) · [English](EN-CSharp-Using-System-Security-Authentication) · [Deutsch](DE-CSharp-Using-System-Security-Authentication) · [Français](FR-CSharp-Using-System-Security-Authentication) · [Italiano](IT-CSharp-Using-System-Security-Authentication) · [Español](ES-CSharp-Using-System-Security-Authentication) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Authentication) · [日本語](JA-CSharp-Using-System-Security-Authentication) · [한국어](KO-CSharp-Using-System-Security-Authentication)

# `using System.Security.Authentication;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

인증 오류와 프로토콜 식별자를 정의합니다.

대표 형식 `SslProtocols`.

## 사용 시점

플랫폼 정책에 따라 TLS 버전을 협상하도록 두려면 `SslProtocols.None`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Authentication;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Authentication;

System.Console.WriteLine(typeof(SslProtocols).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Authentication;
using System;

var protocols = SslProtocols.None;
Console.WriteLine(protocols);
```

## 관련 항목

- [Microsoft Learn · System.Security.Authentication](https://learn.microsoft.com/dotnet/api/system.security.authentication?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
