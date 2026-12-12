[Українська](CSharp-Using-System-Runtime) · [Русский](RU-CSharp-Using-System-Runtime) · [English](EN-CSharp-Using-System-Runtime) · [Deutsch](DE-CSharp-Using-System-Runtime) · [Français](FR-CSharp-Using-System-Runtime) · [Italiano](IT-CSharp-Using-System-Runtime) · [Español](ES-CSharp-Using-System-Runtime) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime) · [日本語](JA-CSharp-Using-System-Runtime) · [한국어](KO-CSharp-Using-System-Runtime)

# `using System.Runtime;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

CLR 런타임 특성과 가비지 수집기 설정을 제공합니다.

대표 형식 `GCSettings`.

## 사용 시점

성능 보고서에 프로세스의 실제 GC 모드를 기록하려면 `GCSettings.IsServerGC`를 읽습니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime;

System.Console.WriteLine(typeof(GCSettings).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime;
using System;

Console.WriteLine(GCSettings.IsServerGC);
```

## 관련 항목

- [Microsoft Learn · System.Runtime](https://learn.microsoft.com/dotnet/api/system.runtime?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
