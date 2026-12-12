[Українська](CSharp-Using-System-Security-Cryptography) · [Русский](RU-CSharp-Using-System-Security-Cryptography) · [English](EN-CSharp-Using-System-Security-Cryptography) · [Deutsch](DE-CSharp-Using-System-Security-Cryptography) · [Français](FR-CSharp-Using-System-Security-Cryptography) · [Italiano](IT-CSharp-Using-System-Security-Cryptography) · [Español](ES-CSharp-Using-System-Security-Cryptography) · [繁體中文](ZH-TW-CSharp-Using-System-Security-Cryptography) · [日本語](JA-CSharp-Using-System-Security-Cryptography) · [한국어](KO-CSharp-Using-System-Security-Cryptography)

# `using System.Security.Cryptography;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

해시, 안전한 난수 및 암호화 기본 연산을 제공합니다.

대표 형식 `SHA256`.

## 사용 시점

`SHA256.HashData`로 바이트 데이터의 지문을 계산하고 신뢰할 수 있는 원본의 기대값과 비교합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.Cryptography;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.Pkcs.dll`, `System.Security.Cryptography.ProtectedData.dll`, `System.Security.Cryptography.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.Cryptography;

System.Console.WriteLine(typeof(SHA256).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.Cryptography;
using System;

byte[] digest = SHA256.HashData("sample"u8);
Console.WriteLine(Convert.ToHexString(digest));
```

## 관련 항목

- [Microsoft Learn · System.Security.Cryptography](https://learn.microsoft.com/dotnet/api/system.security.cryptography?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
