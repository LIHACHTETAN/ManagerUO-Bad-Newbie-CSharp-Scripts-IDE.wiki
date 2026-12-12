[Українська](CSharp-Using-System-Runtime-InteropServices) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices) · [English](EN-CSharp-Using-System-Runtime-InteropServices) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices) · [Français](FR-CSharp-Using-System-Runtime-InteropServices) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices) · [Español](ES-CSharp-Using-System-Runtime-InteropServices) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices)

# `using System.Runtime.InteropServices;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

플랫폼 정보를 제공하고 관리 코드와 네이티브 코드의 상호 운용을 설명합니다.

대표 형식 `RuntimeInformation`.

## 사용 시점

실행 중인 프로세스 아키텍처에 맞는 네이티브 라이브러리 빌드를 고르려면 `RuntimeInformation.ProcessArchitecture`를 사용합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime.InteropServices;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Collections.Immutable.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Text.Json.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime.InteropServices;

System.Console.WriteLine(typeof(RuntimeInformation).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime.InteropServices;
using System;

Console.WriteLine(RuntimeInformation.ProcessArchitecture);
```

## 관련 항목

- [Microsoft Learn · System.Runtime.InteropServices](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
