[Українська](CSharp-Using-System-Xml-Schema) · [Русский](RU-CSharp-Using-System-Xml-Schema) · [English](EN-CSharp-Using-System-Xml-Schema) · [Deutsch](DE-CSharp-Using-System-Xml-Schema) · [Français](FR-CSharp-Using-System-Xml-Schema) · [Italiano](IT-CSharp-Using-System-Xml-Schema) · [Español](ES-CSharp-Using-System-Xml-Schema) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Schema) · [日本語](JA-CSharp-Using-System-Xml-Schema) · [한국어](KO-CSharp-Using-System-Xml-Schema)

# `using System.Xml.Schema;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

XSD를 로드하고 XML 문서 구조를 검증합니다.

대표 형식 `XmlSchemaSet`.

## 사용 시점

가져온 XML을 준비된 스키마에 따라 검증하려면 관련 XSD를 `XmlSchemaSet`에 모읍니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Xml.Schema;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.Xml.Linq.dll`, `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`, `System.Xml.XDocument.dll`

## 짧은 예제 · .cs

```csharp
using System.Xml.Schema;

System.Console.WriteLine(typeof(XmlSchemaSet).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Xml.Schema;
using System;

var schemas = new XmlSchemaSet();
Console.WriteLine(schemas.Count);
```

## 관련 항목

- [Microsoft Learn · System.Xml.Schema](https://learn.microsoft.com/dotnet/api/system.xml.schema?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
