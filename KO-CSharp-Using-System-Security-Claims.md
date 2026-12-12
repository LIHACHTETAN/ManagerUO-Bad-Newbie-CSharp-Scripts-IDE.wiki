[Українська](CSharp-Using-System-Security-Claims) · [Русский](RU-CSharp-Using-System-Security-Claims) · [English](EN-CSharp-Using-System-Security-Claims) · [Deutsch](DE-CSharp-Using-System-Security-Claims) · [Français](FR-CSharp-Using-System-Security-Claims) · [Italiano](IT-CSharp-Using-System-Security-Claims) · [Español](ES-CSharp-Using-System-Security-Claims) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Claims) · [日本語](JA-CSharp-Using-System-Security-Claims) · [한국어](KO-CSharp-Using-System-Security-Claims)

# `using System.Security.Claims;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

권한 부여를 판단하는 데 쓰이는 클레임, ID 및 보안 주체를 나타냅니다.

대표 형식 `Claim`.

## 사용 시점

인증에 성공한 뒤 확인된 이름이나 다른 사용자 특성을 전달하려면 `Claim`과 `ClaimsIdentity`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Claims;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Security.Claims.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Claims.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Claims;

System.Console.WriteLine(typeof(Claim).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Claims;
using System;

var identity = new ClaimsIdentity(new[] { new Claim(ClaimTypes.Name, "Example") }, "Demo");
Console.WriteLine(identity.Name);
```

## 관련 항목

- [Microsoft Learn · System.Security.Claims](https://learn.microsoft.com/dotnet/api/system.security.claims?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
