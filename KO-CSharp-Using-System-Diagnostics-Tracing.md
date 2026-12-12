[Українська](CSharp-Using-System-Diagnostics-Tracing) · [Русский](RU-CSharp-Using-System-Diagnostics-Tracing) · [English](EN-CSharp-Using-System-Diagnostics-Tracing) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Tracing) · [Français](FR-CSharp-Using-System-Diagnostics-Tracing) · [Italiano](IT-CSharp-Using-System-Diagnostics-Tracing) · [Español](ES-CSharp-Using-System-Diagnostics-Tracing) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Tracing) · [日本語](JA-CSharp-Using-System-Diagnostics-Tracing) · [한국어](KO-CSharp-Using-System-Diagnostics-Tracing)

# `using System.Diagnostics.Tracing;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

구조화된 이벤트 게시, 이벤트 수신기 및 페이로드 형식입니다.

대표 형식 `EventSource`.

## 사용 시점

수신기가 활성화된 경우 로컬 진단을 위해 이름이 지정된 이벤트를 기록합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Diagnostics.Tracing;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.Tracing.dll`, `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Diagnostics.Tracing;

System.Console.WriteLine(typeof(EventSource).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Tracing;

using var trace = new EventSource("Example-Inventory");
if (trace.IsEnabled()) trace.Write("Refresh", new { Count = 42 });
Console.WriteLine(trace.Name);
```

## 관련 항목

- [Microsoft Learn · System.Diagnostics.Tracing](https://learn.microsoft.com/dotnet/api/system.diagnostics.tracing?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.tracing?view=net-10.0`
