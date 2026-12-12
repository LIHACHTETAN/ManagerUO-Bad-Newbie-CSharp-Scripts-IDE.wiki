[Українська](CSharp-Using-System-Formats-Asn1) · [Русский](RU-CSharp-Using-System-Formats-Asn1) · [English](EN-CSharp-Using-System-Formats-Asn1) · [Deutsch](DE-CSharp-Using-System-Formats-Asn1) · [Français](FR-CSharp-Using-System-Formats-Asn1) · [Italiano](IT-CSharp-Using-System-Formats-Asn1) · [Español](ES-CSharp-Using-System-Formats-Asn1) · [繁體中文](ZH-TW-CSharp-Using-System-Formats-Asn1) · [日本語](JA-CSharp-Using-System-Formats-Asn1) · [한국어](KO-CSharp-Using-System-Formats-Asn1)

# `using System.Formats.Asn1;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

BER, CER, DER 데이터를 처리하는 ASN.1 이진 읽기 및 쓰기 도구입니다.

대표 형식 `AsnReader`.

## 사용 시점

로컬 인증서나 테스트 데이터에서 DER 정수 필드를 디코딩합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Formats.Asn1;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Formats.Asn1.dll`

## 짧은 예제 · .cs

```csharp
using System.Formats.Asn1;

System.Console.WriteLine(typeof(AsnReader).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Formats.Asn1;

var reader = new AsnReader(new byte[] { 0x02, 0x01, 0x2A }, AsnEncodingRules.DER);
Console.WriteLine(reader.ReadInteger());
```

## 관련 항목

- [Microsoft Learn · System.Formats.Asn1](https://learn.microsoft.com/dotnet/api/system.formats.asn1?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.formats.asn1?view=net-10.0`
