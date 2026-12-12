[Українська](CSharp-Using-System-Security-Cryptography-Xml) · [Русский](RU-CSharp-Using-System-Security-Cryptography-Xml) · [English](EN-CSharp-Using-System-Security-Cryptography-Xml) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography-Xml) · [Français](FR-CSharp-Using-System-Security-Cryptography-Xml) · [Italiano](IT-CSharp-Using-System-Security-Cryptography-Xml) · [Español](ES-CSharp-Using-System-Security-Cryptography-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography-Xml) · [日本語](JA-CSharp-Using-System-Security-Cryptography-Xml) · [한국어](KO-CSharp-Using-System-Security-Cryptography-Xml)

# `using System.Security.Cryptography.Xml;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

XML 문서 서명과 암호화 형식을 제공합니다.

대표 형식 `SignedXml`.

## 사용 시점

XML 서명이 문서의 특정 부분을 대상으로 할 때 요소 식별자가 있는 `Reference`를 사용합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Security.Cryptography.Xml;`
- 어셈블리 `System.Security.Cryptography.Xml.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.Xml.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Security.Cryptography.Xml;

System.Console.WriteLine(typeof(SignedXml).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Cryptography.Xml;
using System;

var reference = new System.Security.Cryptography.Xml.Reference("#message");
Console.WriteLine(reference.Uri);
```

## 관련 항목

- [Microsoft Learn · System.Security.Cryptography.Xml](https://learn.microsoft.com/dotnet/api/system.security.cryptography.xml?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
