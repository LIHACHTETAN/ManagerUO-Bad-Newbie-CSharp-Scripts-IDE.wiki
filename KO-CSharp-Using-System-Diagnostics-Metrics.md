[Українська](CSharp-Using-System-Diagnostics-Metrics) · [Русский](RU-CSharp-Using-System-Diagnostics-Metrics) · [English](EN-CSharp-Using-System-Diagnostics-Metrics) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Metrics) · [Français](FR-CSharp-Using-System-Diagnostics-Metrics) · [Italiano](IT-CSharp-Using-System-Diagnostics-Metrics) · [Español](ES-CSharp-Using-System-Diagnostics-Metrics) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Metrics) · [日本語](JA-CSharp-Using-System-Diagnostics-Metrics) · [한국어](KO-CSharp-Using-System-Diagnostics-Metrics)

# `using System.Diagnostics.Metrics;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

카운터, 히스토그램 등 측정 도구를 제공합니다.

대표 형식 `Meter`.

## 사용 시점

처리한 인벤토리 행 수를 기존 메트릭 리스너에 전달합니다。

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.Metrics;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Diagnostics.DiagnosticSource.dll`

## 짧은 예제 · .cs

```csharp
using System.Diagnostics.Metrics;

System.Console.WriteLine(typeof(Meter).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Metrics;

using var meter = new Meter("Example.Inventory", "1.0");
var counter = meter.CreateCounter<int>("inventory.checked");
counter.Add(1);
Console.WriteLine(counter.Name);
```

## 관련 항목

- [Microsoft Learn · System.Diagnostics.Metrics](https://learn.microsoft.com/dotnet/api/system.diagnostics.metrics?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.metrics?view=net-10.0`
