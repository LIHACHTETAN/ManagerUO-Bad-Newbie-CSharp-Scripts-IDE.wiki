[Українська](CSharp-Using-Microsoft-Win32-SafeHandles) · [Русский](RU-CSharp-Using-Microsoft-Win32-SafeHandles) · [English](EN-CSharp-Using-Microsoft-Win32-SafeHandles) · [Deutsch](DE-CSharp-Using-Microsoft-Win32-SafeHandles) · [Français](FR-CSharp-Using-Microsoft-Win32-SafeHandles) · [Italiano](IT-CSharp-Using-Microsoft-Win32-SafeHandles) · [Español](ES-CSharp-Using-Microsoft-Win32-SafeHandles) · [繁體中文](ZH-TW-CSharp-Using-Microsoft-Win32-SafeHandles) · [日本語](JA-CSharp-Using-Microsoft-Win32-SafeHandles) · [한국어](KO-CSharp-Using-Microsoft-Win32-SafeHandles)

# `using Microsoft.Win32.SafeHandles;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

네이티브 핸들용 관리 래퍼입니다.

대표 형식 `SafeFileHandle`.

## 사용 시점

상호 운용 코드에서 받은 핸들의 해제 주체를 정합니다. 래퍼가 해제할 때 ownsHandle을 설정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using Microsoft.Win32.SafeHandles;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.Win32.Registry.dll`, `System.Diagnostics.Process.dll`, `System.IO.MemoryMappedFiles.dll`, `System.IO.Pipes.dll`, `System.Private.CoreLib.dll`, `System.Runtime.dll`, `System.Security.Cryptography.dll`, `System.Security.Principal.Windows.dll`

## 짧은 예제 · .cs

```csharp
using Microsoft.Win32.SafeHandles;

System.Console.WriteLine(typeof(SafeFileHandle).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using Microsoft.Win32.SafeHandles;

using var sentinel = new SafeFileHandle(IntPtr.Zero, ownsHandle: false);
Console.WriteLine(sentinel.IsInvalid);
```

## 관련 항목

- [Microsoft Learn · Microsoft.Win32.SafeHandles](https://learn.microsoft.com/dotnet/api/microsoft.win32.safehandles?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles?view=net-10.0`
