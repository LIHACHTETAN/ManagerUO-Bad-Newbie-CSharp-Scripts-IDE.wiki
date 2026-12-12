[Українська](CSharp-Using-System-Diagnostics-Eventing-Reader) · [Русский](RU-CSharp-Using-System-Diagnostics-Eventing-Reader) · [English](EN-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Deutsch](DE-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Français](FR-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Italiano](IT-CSharp-Using-System-Diagnostics-Eventing-Reader) · [Español](ES-CSharp-Using-System-Diagnostics-Eventing-Reader) · [繁體中文](ZH-TW-CSharp-Using-System-Diagnostics-Eventing-Reader) · [日本語](JA-CSharp-Using-System-Diagnostics-Eventing-Reader) · [한국어](KO-CSharp-Using-System-Diagnostics-Eventing-Reader)

# `using System.Diagnostics.Eventing.Reader;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Windows 이벤트 로그의 읽기, 쿼리 및 메타데이터 유형입니다.

대표 형식 `PathType`.

## 사용 시점

진단 쿼리에서 파일 기반 로그나 이름이 지정된 로그를 선택합니다. 실제 접근에는 Windows와 EventLog 라이브러리가 필요합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Diagnostics.Eventing.Reader;`
- 어셈블리 `System.Diagnostics.EventLog.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Diagnostics.EventLog.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Diagnostics.Eventing.Reader;

System.Console.WriteLine(typeof(PathType).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Diagnostics.Eventing.Reader;

if (OperatingSystem.IsWindows())
{
    PathType location = PathType.FilePath;
    Console.WriteLine(location);
}
```

## 관련 항목

- [Microsoft Learn · System.Diagnostics.Eventing.Reader](https://learn.microsoft.com/dotnet/api/system.diagnostics.eventing.reader?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.eventing.reader?view=dotnet-plat-ext-10.0`
