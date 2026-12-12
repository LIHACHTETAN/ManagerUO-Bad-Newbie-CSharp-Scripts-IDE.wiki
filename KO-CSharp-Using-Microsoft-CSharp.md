[Українська](CSharp-Using-Microsoft-CSharp) · [Русский](RU-CSharp-Using-Microsoft-CSharp) · [English](EN-CSharp-Using-Microsoft-CSharp) · [Deutsch](DE-CSharp-Using-Microsoft-CSharp) · [Français](FR-CSharp-Using-Microsoft-CSharp) · [Italiano](IT-CSharp-Using-Microsoft-CSharp) · [Español](ES-CSharp-Using-Microsoft-CSharp) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-CSharp) · [日本語](JA-CSharp-Using-Microsoft-CSharp) · [한국어](KO-CSharp-Using-Microsoft-CSharp)

# `using Microsoft.CSharp;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

기존 CodeDOM 소스 생성기용 C# 공급자입니다.

대표 형식 `CSharpCodeProvider`.

## 사용 시점

System.CodeDom 패키지를 참조하는 기존 코드 생성 흐름에서 사용합니다. FileExtension은 컴파일러 실행 없이 확인할 수 있습니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using Microsoft.CSharp;`
- 어셈블리 `System.CodeDom.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.CodeDom.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using Microsoft.CSharp;

System.Console.WriteLine(typeof(CSharpCodeProvider).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.CSharp;

using var provider = new CSharpCodeProvider();
Console.WriteLine(provider.FileExtension);
```

## 관련 항목

- [Microsoft Learn · Microsoft.CSharp](https://learn.microsoft.com/dotnet/api/microsoft.csharp?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.csharp?view=dotnet-plat-ext-10.0`
