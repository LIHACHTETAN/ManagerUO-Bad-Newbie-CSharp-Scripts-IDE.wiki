[Українська](CSharp-Using-System-Configuration) · [Русский](RU-CSharp-Using-System-Configuration) · [English](EN-CSharp-Using-System-Configuration) · [Deutsch](DE-CSharp-Using-System-Configuration) · [Français](FR-CSharp-Using-System-Configuration) · [Italiano](IT-CSharp-Using-System-Configuration) · [Español](ES-CSharp-Using-System-Configuration) · [繁體中文](ZH-TW-CSharp-Using-System-Configuration) · [日本語](JA-CSharp-Using-System-Configuration) · [한국어](KO-CSharp-Using-System-Configuration)

# `using System.Configuration;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

XML 앱 구성 섹션과 호환되는 형식입니다.

대표 형식 `AppSettingsSection`.

## 사용 시점

app.config 섹션을 다루는 코드를 유지할 때 사용하며, 필요한 경우 System.Configuration.ConfigurationManager 패키지를 추가합니다.

## 엔진에서 사용 가능 여부

- 추가 어셈블리 참조 필요 `using System.Configuration;`
- 어셈블리 `System.Configuration.ConfigurationManager.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.Configuration.ConfigurationManager.dll`, `System.Security.Permissions.dll`

## 짧은 예제 · .cs

외부 어셈블리 예제를 실행하려면 배포본에 추가 종속성이 필요합니다.

```csharp
using System.Configuration;

System.Console.WriteLine(typeof(AppSettingsSection).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;
using System.Configuration;

var section = new AppSettingsSection();
section.Settings.Add("interval", "15");
Console.WriteLine(section.Settings["interval"].Value);
```

## 관련 항목

- [Microsoft Learn · System.Configuration](https://learn.microsoft.com/dotnet/api/system.configuration?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system.configuration?view=dotnet-plat-ext-10.0`
