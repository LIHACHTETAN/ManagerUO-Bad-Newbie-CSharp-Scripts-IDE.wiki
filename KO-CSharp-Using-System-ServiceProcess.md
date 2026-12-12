[Українська](CSharp-Using-System-ServiceProcess) · [Русский](RU-CSharp-Using-System-ServiceProcess) · [English](EN-CSharp-Using-System-ServiceProcess) · [Deutsch](DE-CSharp-Using-System-ServiceProcess) · [Français](FR-CSharp-Using-System-ServiceProcess) · [Italiano](IT-CSharp-Using-System-ServiceProcess) · [Español](ES-CSharp-Using-System-ServiceProcess) · [繁體中文](ZH-TW-CSharp-Using-System-ServiceProcess) · [日本語](JA-CSharp-Using-System-ServiceProcess) · [한국어](KO-CSharp-Using-System-ServiceProcess)

# `using System.ServiceProcess;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

Windows 서비스를 조회하고 서비스 제어 인터페이스를 제공합니다.

대표 형식 `ServiceController`.

## 사용 시점

Windows 관리 도구가 시스템 이름으로 설치된 서비스를 찾으려면 `ServiceController`를 사용합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.ServiceProcess;`
- 어셈블리 `System.ServiceProcess.ServiceController.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Security.Permissions.dll`, `System.ServiceProcess.ServiceController.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.ServiceProcess;

System.Console.WriteLine(typeof(ServiceController).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.ServiceProcess;
using System;

using var service = new ServiceController("ExampleService");
Console.WriteLine(service.ServiceName);
```

## 관련 항목

- [Microsoft Learn · System.ServiceProcess](https://learn.microsoft.com/dotnet/api/system.serviceprocess?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
