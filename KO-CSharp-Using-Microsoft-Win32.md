[Українська](CSharp-Using-Microsoft-Win32) · [Русский](RU-CSharp-Using-Microsoft-Win32) · [English](EN-CSharp-Using-Microsoft-Win32) · [Deutsch](DE-CSharp-Using-Microsoft-Win32) · [Français](FR-CSharp-Using-Microsoft-Win32) · [Italiano](IT-CSharp-Using-Microsoft-Win32) · [Español](ES-CSharp-Using-Microsoft-Win32) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32) · [日本語](JA-CSharp-Using-Microsoft-Win32) · [한국어](KO-CSharp-Using-Microsoft-Win32)

# `using Microsoft.Win32;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Windows 레지스트리의 키, 하이브, 뷰를 제공합니다.

대표 형식 `RegistryHive`.

## 사용 시점

Windows 도구에서 RegistryHive로 설정의 저장 범위를 표현합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Win32;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.Win32.Registry.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.Win32.Registry.dll`, `Microsoft.Win32.SystemEvents.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.Win32;

System.Console.WriteLine(typeof(RegistryHive).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Win32;

if (OperatingSystem.IsWindows())
{
    RegistryHive scope = RegistryHive.CurrentUser;
    Console.WriteLine(scope);
}
```

## 관련 항목

- [Microsoft Learn · Microsoft.Win32](https://learn.microsoft.com/dotnet/api/microsoft.win32?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32?view=net-10.0`
