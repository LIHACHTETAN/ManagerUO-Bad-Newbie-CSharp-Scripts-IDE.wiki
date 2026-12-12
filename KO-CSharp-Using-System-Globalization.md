[Українська](CSharp-Using-System-Globalization) · [Русский](RU-CSharp-Using-System-Globalization) · [English](EN-CSharp-Using-System-Globalization) · [Deutsch](DE-CSharp-Using-System-Globalization) · [Français](FR-CSharp-Using-System-Globalization) · [Italiano](IT-CSharp-Using-System-Globalization) · [Español](ES-CSharp-Using-System-Globalization) · [繁體中文](ZH-TW-CSharp-Using-System-Globalization) · [日本語](JA-CSharp-Using-System-Globalization) · [한국어](KO-CSharp-Using-System-Globalization)

# `using System.Globalization;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

숫자, 날짜, 달력의 문화권 규칙입니다.

대표 형식 `CultureInfo`.

## 사용 시점

저장 형식은 InvariantCulture를 사용하고 화면 표시에는 원하는 문화권을 지정합니다。

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Globalization;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 짧은 예제 · .cs

```csharp
using System.Globalization;

System.Console.WriteLine(typeof(CultureInfo).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Globalization;

decimal amount = decimal.Parse("42.5", CultureInfo.InvariantCulture);
Console.WriteLine(amount.ToString("0.00", CultureInfo.InvariantCulture));
```

## 관련 항목

- [Microsoft Learn · System.Globalization](https://learn.microsoft.com/dotnet/api/system.globalization?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.globalization?view=net-10.0`
