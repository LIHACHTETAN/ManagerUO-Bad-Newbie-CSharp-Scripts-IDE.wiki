[Українська](CSharp-Using-System-Net-Security) · [Русский](RU-CSharp-Using-System-Net-Security) · [English](EN-CSharp-Using-System-Net-Security) · [Deutsch](DE-CSharp-Using-System-Net-Security) · [Français](FR-CSharp-Using-System-Net-Security) · [Italiano](IT-CSharp-Using-System-Net-Security) · [Español](ES-CSharp-Using-System-Net-Security) · [繁體中文](ZH-TW-CSharp-Using-System-Net-Security) · [日本語](JA-CSharp-Using-System-Net-Security) · [한국어](KO-CSharp-Using-System-Net-Security)

# `using System.Net.Security;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

TLS와 보안 스트림의 인증을 구성합니다.

대표 형식 `SslClientAuthenticationOptions`.

## 사용 시점

`SslStream`으로 클라이언트 TLS를 직접 관리할 때 `SslClientAuthenticationOptions.TargetHost`에 예상 서버 DNS 이름을 설정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Net.Security;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Net.Primitives.dll`, `System.Net.Security.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Net.Primitives.dll`, `System.Net.Security.dll`

## 짧은 예제 · .cs

```csharp
using System.Net.Security;

System.Console.WriteLine(typeof(SslClientAuthenticationOptions).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Net.Security;
using System;

var options = new SslClientAuthenticationOptions { TargetHost = "example.invalid" };
Console.WriteLine(options.TargetHost);
```

## 관련 항목

- [Microsoft Learn · System.Net.Security](https://learn.microsoft.com/dotnet/api/system.net.security?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
