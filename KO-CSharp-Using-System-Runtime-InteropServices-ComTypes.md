[Українська](CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Русский](RU-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [English](EN-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Deutsch](DE-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Français](FR-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Italiano](IT-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [Español](ES-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [繁體中文](ZH-TW-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [日本語](JA-CSharp-Using-System-Runtime-InteropServices-ComTypes) · [한국어](KO-CSharp-Using-System-Runtime-InteropServices-ComTypes)

# `using System.Runtime.InteropServices.ComTypes;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Windows 상호 운용에 필요한 COM 인터페이스와 레이아웃을 나타냅니다.

대표 형식 `STATSTG`.

## 사용 시점

Windows COM 구성 요소가 `IStream.Stat`으로 반환한 스트림 크기는 `STATSTG.cbSize`에서 읽습니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Runtime.InteropServices.ComTypes;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Private.CoreLib.dll`, `System.Runtime.InteropServices.dll`

## 짧은 예제 · .cs

```csharp
using System.Runtime.InteropServices.ComTypes;

System.Console.WriteLine(typeof(STATSTG).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Runtime.InteropServices.ComTypes;
using System;

var storage = new STATSTG { cbSize = 128 };
Console.WriteLine(storage.cbSize);
```

## 관련 항목

- [Microsoft Learn · System.Runtime.InteropServices.ComTypes](https://learn.microsoft.com/dotnet/api/system.runtime.interopservices.comtypes?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
