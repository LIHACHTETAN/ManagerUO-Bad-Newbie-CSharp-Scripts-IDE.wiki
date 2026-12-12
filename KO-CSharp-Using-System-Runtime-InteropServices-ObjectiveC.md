[Українська](CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ObjectiveC) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ObjectiveC)

# `using System.Runtime.InteropServices.ObjectiveC;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Apple 플랫폼에서 추적되는 Objective-C 상호 운용 형식을 담습니다.

대표 형식 `ObjectiveCTrackedTypeAttribute`.

## 사용 시점

Apple용 Objective-C 상호 운용 런타임이 추적하는 형식을 검토할 때 `ObjectiveCTrackedTypeAttribute`를 참고합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime.InteropServices.ObjectiveC;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime.InteropServices.ObjectiveC;

System.Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime.InteropServices.ObjectiveC;
using System;

Console.WriteLine(typeof(ObjectiveCTrackedTypeAttribute).Name);
```

## 관련 항목

- [Microsoft Learn · System.Runtime.InteropServices.ObjectiveC](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.objectivec?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
