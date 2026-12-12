[Українська](CSharp-Using-System-Xml) · [Русский](RU-CSharp-Using-System-Xml) · [English](EN-CSharp-Using-System-Xml) · [Deutsch](DE-CSharp-Using-System-Xml) · [Français](FR-CSharp-Using-System-Xml) · [Italiano](IT-CSharp-Using-System-Xml) · [Español](ES-CSharp-Using-System-Xml) · [繁體中文](ZH-TW-CSharp-Using-System-Xml) · [日本語](JA-CSharp-Using-System-Xml) · [한국어](KO-CSharp-Using-System-Xml)

# `using System.Xml;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

스트리밍 리더, 라이터 및 DOM을 사용해 XML을 읽고 씁니다.

대표 형식 `XmlReader`.

## 사용 시점

전체 트리를 로드하지 않고 XML 문서에서 개별 요소를 추출하려면 `XmlReader`로 순차적으로 읽습니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Xml;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Data.Common.dll`, `System.Private.DataContractSerialization.dll`, `System.Private.Xml.dll`, `System.Runtime.Serialization.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 짧은 예제 · .cs

```csharp
using System.Xml;

System.Console.WriteLine(typeof(XmlReader).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Xml;
using System;

using var xml = XmlReader.Create(new System.IO.StringReader("<count>42</count>"));
xml.MoveToContent();
Console.WriteLine(xml.ReadElementContentAsInt());
```

## 관련 항목

- [Microsoft Learn · System.Xml](https://learn.microsoft.com/dotnet/api/system.xml?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
