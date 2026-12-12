[Українська](CSharp-Using-System-Xml-Resolvers) · [Русский](RU-CSharp-Using-System-Xml-Resolvers) · [English](EN-CSharp-Using-System-Xml-Resolvers) · [Deutsch](DE-CSharp-Using-System-Xml-Resolvers) · [Français](FR-CSharp-Using-System-Xml-Resolvers) · [Italiano](IT-CSharp-Using-System-Xml-Resolvers) · [Español](ES-CSharp-Using-System-Xml-Resolvers) · [繁體中文](ZH-TW-CSharp-Using-System-Xml-Resolvers) · [日本語](JA-CSharp-Using-System-Xml-Resolvers) · [한국어](KO-CSharp-Using-System-Xml-Resolvers)

# `using System.Xml.Resolvers;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

미리 로드한 데이터에서 XML 엔터티를 확인해 명시적으로 오프라인에서 처리합니다.

대표 형식 `XmlPreloadedResolver`.

## 사용 시점

오프라인에서도 알려진 XML 리소스를 미리 로드한 사본에서 확인하려면 `XmlPreloadedResolver`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Xml.Resolvers;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.Xml.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.Xml.dll`, `System.Xml.ReaderWriter.dll`

## 짧은 예제 · .cs

```csharp
using System.Xml.Resolvers;

System.Console.WriteLine(typeof(XmlPreloadedResolver).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Xml.Resolvers;
using System;

var resolver = new XmlPreloadedResolver(null, XmlKnownDtds.None);
Console.WriteLine(resolver.GetType().Name);
```

## 관련 항목

- [Microsoft Learn · System.Xml.Resolvers](https://learn.microsoft.com/dotnet/api/system.xml.resolvers?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
