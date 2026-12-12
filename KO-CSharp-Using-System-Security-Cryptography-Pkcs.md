[Українська](CSharp-Using-System-Security-Cryptography-Pkcs) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Pkcs) · [English](EN-CSharp-Using-System-Security-Cryptography-Pkcs) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Pkcs) · [Français](FR-CSharp-Using-System-Security-Cryptography-Pkcs) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Pkcs) · [Español](ES-CSharp-Using-System-Security-Cryptography-Pkcs) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Pkcs) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Pkcs) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Pkcs)

# `using System.Security.Cryptography.Pkcs;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

CMS/PKCS #7 서명 메시지 또는 암호화 봉투 메시지를 나타냅니다.

대표 형식 `SignedCms`.

## 사용 시점

CMS 또는 PKCS#7 컨테이너로 받은 콘텐츠의 서명을 검증하려면 `SignedCms`를 사용합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Security.Cryptography.Pkcs;`
- 어셈블리 `System.Security.Cryptography.Pkcs.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Cryptography.Pkcs.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Security.Cryptography.Pkcs;

System.Console.WriteLine(typeof(SignedCms).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Cryptography.Pkcs;
using System;

var cms = new SignedCms(new ContentInfo("sample"u8.ToArray()));
Console.WriteLine(cms.ContentInfo.Content.Length);
```

## 관련 항목

- [Microsoft Learn · System.Security.Cryptography.Pkcs](https://learn.microsoft.com/dotnet/api/system.security.cryptography.pkcs?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
