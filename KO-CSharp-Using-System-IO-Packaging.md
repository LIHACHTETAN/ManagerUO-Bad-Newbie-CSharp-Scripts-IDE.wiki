[Українська](CSharp-Using-System-IO-Packaging) · [Русский](RU-CSharp-Using-System-IO-Packaging) · [English](EN-CSharp-Using-System-IO-Packaging) · [Deutsch](DE-CSharp-Using-System-IO-Packaging) · [Français](FR-CSharp-Using-System-IO-Packaging) · [Italiano](IT-CSharp-Using-System-IO-Packaging) · [Español](ES-CSharp-Using-System-IO-Packaging) · [繁體中文](ZH-TW-CSharp-Using-System-IO-Packaging) · [日本語](JA-CSharp-Using-System-IO-Packaging) · [한국어](KO-CSharp-Using-System-IO-Packaging)

# `using System.IO.Packaging;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Open XML 컨테이너처럼 파트와 관계로 구성된 패키지를 읽거나 씁니다.

대표 형식 `Package`.

## 사용 시점

Open XML 문서의 파트 간 관계를 찾거나 만들려면 `Package`를 사용합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.IO.Packaging;`
- 어셈블리 `System.IO.Packaging.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.IO.Packaging.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.IO.Packaging;

System.Console.WriteLine(typeof(Package).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.IO.Packaging;
using System;
using System.Linq;

using var contents = new System.IO.MemoryStream();
using var package = Package.Open(contents, System.IO.FileMode.Create);
Console.WriteLine(package.GetParts().Count());
```

## 관련 항목

- [Microsoft Learn · System.IO.Packaging](https://learn.microsoft.com/dotnet/api/system.io.packaging?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
