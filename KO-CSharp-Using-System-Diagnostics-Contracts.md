[Українська](CSharp-Using-System-Diagnostics-Contracts) · [Русский](RU-CSharp-Using-System-Diagnostics-Contracts) · [English](EN-CSharp-Using-System-Diagnostics-Contracts) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Contracts) · [Français](FR-CSharp-Using-System-Diagnostics-Contracts) · [Italiano](IT-CSharp-Using-System-Diagnostics-Contracts) · [Español](ES-CSharp-Using-System-Diagnostics-Contracts) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Contracts) · [日本語](JA-CSharp-Using-System-Diagnostics-Contracts) · [한국어](KO-CSharp-Using-System-Diagnostics-Contracts)

# `using System.Diagnostics.Contracts;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

기존 Code Contracts 주석과 실패 분류입니다.

대표 형식 `ContractFailureKind`.

## 사용 시점

사전 조건, 사후 조건 또는 불변식을 사용하는 이전 코드의 실패를 해석합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.Contracts;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.Contracts.dll`, `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Diagnostics.Contracts;

System.Console.WriteLine(typeof(ContractFailureKind).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Contracts;

ContractFailureKind failure = ContractFailureKind.Precondition;
Console.WriteLine(failure);
```

## 관련 항목

- [Microsoft Learn · System.Diagnostics.Contracts](https://learn.microsoft.com/dotnet/api/system.diagnostics.contracts?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.contracts?view=net-10.0`
