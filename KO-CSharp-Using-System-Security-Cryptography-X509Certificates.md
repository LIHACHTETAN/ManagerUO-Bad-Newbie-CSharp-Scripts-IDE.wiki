[Українська](CSharp-Using-System-Security-Cryptography-X509Certificates) · [Русский](RU-CSharp-Using-System-Security-Cryptography-X509Certificates) · [English](EN-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Français](FR-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-X509Certificates) · [Español](ES-CSharp-Using-System-Security-Cryptography-X509Certificates) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-X509Certificates) · [日本語](JA-CSharp-Using-System-Security-Cryptography-X509Certificates) · [한국어](KO-CSharp-Using-System-Security-Cryptography-X509Certificates)

# `using System.Security.Cryptography.X509Certificates;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

X.509 인증서, 인증서 요청 및 인증서 체인을 읽고 관리합니다.

대표 형식 `X509Certificate2`.

## 사용 시점

인증서 검증 전에 X.509 주체 이름을 표시하거나 검사하려면 `X500DistinguishedName`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Cryptography.X509Certificates;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Security.Cryptography.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Cryptography.dll`, `System.Windows.Extensions.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Cryptography.X509Certificates;

System.Console.WriteLine(typeof(X509Certificate2).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Cryptography.X509Certificates;
using System;

var subject = new X500DistinguishedName("CN=Example");
Console.WriteLine(subject.Name);
```

## 관련 항목

- [Microsoft Learn · System.Security.Cryptography.X509Certificates](https://learn.microsoft.com/dotnet/api/system.security.cryptography.x509certificates?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
