[Українська](CSharp-Using-System-Security-AccessControl) · [Русский](RU-CSharp-Using-System-Security-AccessControl) · [English](EN-CSharp-Using-System-Security-AccessControl) · [Deutsch](DE-CSharp-Using-System-Security-AccessControl) · [Français](FR-CSharp-Using-System-Security-AccessControl) · [Italiano](IT-CSharp-Using-System-Security-AccessControl) · [Español](ES-CSharp-Using-System-Security-AccessControl) · [繁體中文](ZH-TW-CSharp-Using-System-Security-AccessControl) · [日本語](JA-CSharp-Using-System-Security-AccessControl) · [한국어](KO-CSharp-Using-System-Security-AccessControl)

# `using System.Security.AccessControl;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Windows 접근 제어 목록, 규칙 및 접근 권한을 나타냅니다.

대표 형식 `AccessControlType`.

## 사용 시점

Windows 접근 규칙에서 특정 계정을 허용하거나 거부하려면 `AccessControlType`을 선택합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Security.AccessControl;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `Microsoft.Win32.Registry.dll`, `System.IO.FileSystem.AccessControl.dll`, `System.Security.AccessControl.dll`, `System.Threading.AccessControl.dll`

## 짧은 예제 · .cs

```csharp
using System.Security.AccessControl;

System.Console.WriteLine(typeof(AccessControlType).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Security.AccessControl;
using System;

var access = AccessControlType.Allow;
Console.WriteLine(access);
```

## 관련 항목

- [Microsoft Learn · System.Security.AccessControl](https://learn.microsoft.com/dotnet/api/system.security.accesscontrol?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
