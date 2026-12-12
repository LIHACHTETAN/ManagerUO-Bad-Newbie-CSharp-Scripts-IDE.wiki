[Українська](CSharp-Using-System-Xml-Xsl-Runtime) · [Русский](RU-CSharp-Using-System-Xml-Xsl-Runtime) · [English](EN-CSharp-Using-System-Xml-Xsl-Runtime) · [Deutsch](DE-CSharp-Using-System-Xml-Xsl-Runtime) · [Français](FR-CSharp-Using-System-Xml-Xsl-Runtime) · [Italiano](IT-CSharp-Using-System-Xml-Xsl-Runtime) · [Español](ES-CSharp-Using-System-Xml-Xsl-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Xsl-Runtime) · [日本語](JA-CSharp-Using-System-Xml-Xsl-Runtime) · [한국어](KO-CSharp-Using-System-Xml-Xsl-Runtime)

# `using System.Xml.Xsl.Runtime;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

스타일시트에서 생성된 코드를 실행하는 인프라를 담습니다.

대표 형식 `XmlQueryRuntime`.

## 사용 시점

컴파일된 XSLT 내부 진단에는 `XmlQueryRuntime`을 살펴보고 일반 변환 실행에는 `XslCompiledTransform`을 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Xml.Xsl.Runtime;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.Xml.dll`

## 짧은 예제 · .cs

```csharp
using System.Xml.Xsl.Runtime;

System.Console.WriteLine(typeof(XmlQueryRuntime).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Xml.Xsl.Runtime;
using System;

Console.WriteLine(typeof(XmlQueryRuntime).Namespace);
```

## 관련 항목

- [Microsoft Learn · System.Xml.Xsl.Runtime](https://learn.microsoft.com/dotnet/api/system.xml.xsl.runtime?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
