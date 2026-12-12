[Українська](CSharp-Using-System-Diagnostics-CodeAnalysis) · [Русский](RU-CSharp-Using-System-Diagnostics-CodeAnalysis) · [English](EN-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Deutsch](DE-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Français](FR-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Italiano](IT-CSharp-Using-System-Diagnostics-CodeAnalysis) · [Español](ES-CSharp-Using-System-Diagnostics-CodeAnalysis) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-CodeAnalysis) · [日本語](JA-CSharp-Using-System-Diagnostics-CodeAnalysis) · [한국어](KO-CSharp-Using-System-Diagnostics-CodeAnalysis)

# `using System.Diagnostics.CodeAnalysis;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

널 가능성 등 컴파일러 분석을 위한 특성입니다.

대표 형식 `NotNullWhenAttribute`.

## 사용 시점

성공 시 값이 제공되는 Try 메서드의 출력에 NotNullWhen을 표시합니다。

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.CodeAnalysis;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 짧은 예제 · .cs

```csharp
using System.Diagnostics.CodeAnalysis;

System.Console.WriteLine(typeof(NotNullWhenAttribute).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.CodeAnalysis;

if (TryLabel(" Iron ", out var label)) Console.WriteLine(label.Length);

static bool TryLabel(string input, [NotNullWhen(true)] out string? value)
{
    value = string.IsNullOrWhiteSpace(input) ? null : input.Trim();
    return value is not null;
}
```

## 관련 항목

- [Microsoft Learn · System.Diagnostics.CodeAnalysis](https://learn.microsoft.com/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.codeanalysis?view=net-10.0`
