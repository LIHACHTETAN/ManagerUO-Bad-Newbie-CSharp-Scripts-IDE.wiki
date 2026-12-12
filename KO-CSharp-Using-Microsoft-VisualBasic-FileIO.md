[Українська](CSharp-Using-Microsoft-VisualBasic-FileIO) · [Русский](RU-CSharp-Using-Microsoft-VisualBasic-FileIO) · [English](EN-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Deutsch](DE-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Français](FR-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Italiano](IT-CSharp-Using-Microsoft-VisualBasic-FileIO) · [Español](ES-CSharp-Using-Microsoft-VisualBasic-FileIO) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-VisualBasic-FileIO) · [日本語](JA-CSharp-Using-Microsoft-VisualBasic-FileIO) · [한국어](KO-CSharp-Using-Microsoft-VisualBasic-FileIO)

# `using Microsoft.VisualBasic.FileIO;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Visual Basic에서 제공하는 텍스트 구문 분석과 파일 작업입니다.

대표 형식 `TextFieldParser`.

## 사용 시점

TextFieldParser로 따옴표가 있는 CSV 필드를 읽습니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.VisualBasic.FileIO;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.VisualBasic.Core.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.VisualBasic.Core.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.VisualBasic.FileIO;

System.Console.WriteLine(typeof(TextFieldParser).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.VisualBasic.FileIO;

using var input = new System.IO.StringReader("\"Iron, pure\",42");
using var parser = new TextFieldParser(input);
parser.SetDelimiters(",");
Console.WriteLine(parser.ReadFields()![0]);
```

## 관련 항목

- [Microsoft Learn · Microsoft.VisualBasic.FileIO](https://learn.microsoft.com/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio?view=net-10.0`
