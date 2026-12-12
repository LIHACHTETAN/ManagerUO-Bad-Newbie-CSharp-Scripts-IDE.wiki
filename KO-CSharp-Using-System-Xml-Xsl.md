[Українська](CSharp-Using-System-Xml-Xsl) · [Русский](RU-CSharp-Using-System-Xml-Xsl) · [English](EN-CSharp-Using-System-Xml-Xsl) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl) · [Français](FR-CSharp-Using-System-Xml-Xsl) · [Italiano](IT-CSharp-Using-System-Xml-Xsl) · [Español](ES-CSharp-Using-System-Xml-Xsl) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl) · [日本語](JA-CSharp-Using-System-Xml-Xsl) · [한국어](KO-CSharp-Using-System-Xml-Xsl)

# `using System.Xml.Xsl;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

XSLT 인수를 구성하고 스타일시트 변환을 실행합니다.

대표 형식 `XsltArgumentList`.

## 사용 시점

보고서마다 항목 한도를 다르게 주는 등 재사용 XSLT 변환에 매개 변수를 전달하려면 `XsltArgumentList`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Xml.Xsl;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.Xml.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 짧은 예제 · .cs

```csharp
using System.Xml.Xsl;

System.Console.WriteLine(typeof(XsltArgumentList).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Xml.Xsl;
using System;

var arguments = new XsltArgumentList();
arguments.AddParam("limit", "", 5);
Console.WriteLine(arguments.GetParam("limit", ""));
```

## 관련 항목

- [Microsoft Learn · System.Xml.Xsl](https://learn.microsoft.com/dotnet/api/system.xml.xsl?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
