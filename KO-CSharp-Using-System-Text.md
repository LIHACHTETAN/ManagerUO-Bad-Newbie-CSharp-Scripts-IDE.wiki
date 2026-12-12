[Українська](CSharp-Using-System-Text) · [Русский](RU-CSharp-Using-System-Text) · [English](EN-CSharp-Using-System-Text) · [Deutsch](DE-CSharp-Using-System-Text) · [Français](FR-CSharp-Using-System-Text) · [Italiano](IT-CSharp-Using-System-Text) · [Español](ES-CSharp-Using-System-Text) · [繁體中文](ZH-TW-CSharp-Using-System-Text) · [日本語](JA-CSharp-Using-System-Text) · [한국어](KO-CSharp-Using-System-Text)

# `using System.Text;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

텍스트를 구성하고 인코딩하며 Unicode 스칼라 값을 처리합니다.

대표 형식 `StringBuilder`.

## 사용 시점

보고서나 로그에 문자열을 여러 번 추가하고 루프 뒤 최종 문자열만 필요할 때 `StringBuilder`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Text;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Text.Encoding.CodePages.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Text.Encoding.Extensions.dll`

## 짧은 예제 · .cs

```csharp
using System.Text;

System.Console.WriteLine(typeof(StringBuilder).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Text;
using System;

var text = new StringBuilder();
text.Append("Count = ").Append(3);
Console.WriteLine(text.ToString());
```

## 관련 항목

- [Microsoft Learn · System.Text](https://learn.microsoft.com/dotnet/api/system.text?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
