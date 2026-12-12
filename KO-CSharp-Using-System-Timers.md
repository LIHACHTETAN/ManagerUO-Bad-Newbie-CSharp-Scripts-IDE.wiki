[Українська](CSharp-Using-System-Timers) · [Русский](RU-CSharp-Using-System-Timers) · [English](EN-CSharp-Using-System-Timers) · [Deutsch](DE-CSharp-Using-System-Timers) · [Français](FR-CSharp-Using-System-Timers) · [Italiano](IT-CSharp-Using-System-Timers) · [Español](ES-CSharp-Using-System-Timers) · [繁體中文](ZH-TW-CSharp-Using-System-Timers) · [日本語](JA-CSharp-Using-System-Timers) · [한국어](KO-CSharp-Using-System-Timers)

# `using System.Timers;`

[C# 네임스페이스](KO-CSharp-Using-Index)

## 용도

타이머 간격이 지나면 이벤트가 한 번 또는 반복해서 발생하도록 예약합니다.

대표 형식 `Timer`.

## 사용 시점

지정 간격 뒤 진단 콜백이 한 번만 필요하면 `System.Timers.Timer`에 `AutoReset = false`를 설정합니다.

## 엔진에서 사용 가능 여부

- 명시적 지시문 `using System.Timers;`
- 그래픽 클라이언트, 백그라운드 세션, 오프라인 편집기
- 어셈블리 `System.ComponentModel.TypeConverter.dll`
- 어셈블리가 형식을 다른 DLL로 전달함 `System.ComponentModel.TypeConverter.dll`

## 짧은 예제 · .cs

```csharp
using System.Timers;

System.Console.WriteLine(typeof(Timer).Name);
```

## 실용 예제 · .cs

각 코드 블록은 개별적으로 실행하세요.

```csharp
using System.Timers;
using System;

using var timer = new System.Timers.Timer(250) { AutoReset = false };
Console.WriteLine(timer.Interval);
```

## 관련 항목

- [Microsoft Learn · System.Timers](https://learn.microsoft.com/dotnet/api/system.timers?view=net-10.0)
- [C# · using](KO-CSharp-Keyword-using)
- [DLL · NuGet](KO-CSharp-Libraries-NuGet)
