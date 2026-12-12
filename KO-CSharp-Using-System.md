[Українська](CSharp-Using-System) · [Русский](RU-CSharp-Using-System) · [English](EN-CSharp-Using-System) · [Deutsch](DE-CSharp-Using-System) · [Français](FR-CSharp-Using-System) · [Italiano](IT-CSharp-Using-System) · [Español](ES-CSharp-Using-System) · [繁體中文](ZH-TW-CSharp-Using-System) · [日本語](JA-CSharp-Using-System) · [한국어](KO-CSharp-Using-System)

# `using System;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

날짜, 숫자, 예외를 다루는 기본 형식입니다.

대표 형식 `DateTimeOffset`.

## 사용 시점

로그에는 UTC 오프셋을 보존하는 DateTimeOffset을 사용합니다.

## 엔진에서 사용 가능 여부

- .csx에서 자동으로 가져옴 `using System;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.TypeConverter.dll`, `System.ComponentModel.dll`, `System.Configuration.ConfigurationManager.dll`, `System.Console.dll`, `System.Memory.dll`, `System.Private.CoreLib.dll`, `System.Private.Uri.dll`, `System.Runtime.InteropServices.dll`, `System.Runtime.dll`, `System.Security.Permissions.dll`, `System.Threading.Thread.dll`

## 짧은 예제 · .cs

```csharp
using System;

System.Console.WriteLine(typeof(DateTimeOffset).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System;

var ready = new DateTimeOffset(2026, 11, 1, 8, 0, 0, TimeSpan.Zero);
Console.WriteLine(ready.AddMinutes(15).ToString("O"));
```

## 관련 항목

- [Microsoft Learn · System](https://learn.microsoft.com/dotnet/api/system?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
- `https://learn.microsoft.com/en-us/dotnet/api/system?view=net-10.0`
